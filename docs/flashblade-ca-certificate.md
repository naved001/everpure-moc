# Realm certificate that clients can trust as a CA

The self-signed certificate the FlashBlade generates for a realm (see "TLS Configuration" in
`flashblade-setup.md`) does not set `CA:TRUE`. HAProxy in `object-storage-proxy` will not accept a
certificate without it as a trust anchor (`backend.cacert`). Instead, generate the certificate with
openssl, import it on the FlashBlade, and give the same `.crt` to the cluster.

The certificate is self-signed with `CA:TRUE`. It names only the realm's data IP, in both the CN and
the SAN. A name constraint limits it to that one IP, so even though it is a CA it cannot vouch for
anything else. It uses RSA-3072 and SHA-256, both FIPS-approved algorithms.

Only the IP is needed. The S3 name (for example `s3.hub.se.massopen.cloud`) resolves to the
object-storage-proxy Service, not to the FlashBlade, and HAProxy reaches the FlashBlade by IP.
tlshd also connects by IP.

Used so far for: compliant-dev-infra, se-prod-hub (`10.9.17.10`).

## 1. Generate the key and certificate

Set the realm name and its `interface_address` from `ansible/group_vars/all/realms.yaml`:

```bash
REALM=se-prod-hub
IP=10.9.17.10

openssl req -x509 -newkey rsa:3072 -sha256 -days 730 -noenc \
  -keyout $REALM-fb.key -out $REALM-fb.crt \
  -subj "/CN=$IP" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:0" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment,keyCertSign" \
  -addext "extendedKeyUsage=serverAuth" \
  -addext "subjectAltName=IP:$IP" \
  -addext "nameConstraints=critical,permitted;IP:$IP/255.255.255.255"
```

Check it:

```bash
openssl x509 -in $REALM-fb.crt -noout -text | grep -A16 'X509v3 extensions'
openssl verify -CAfile $REALM-fb.crt -verify_ip $IP $REALM-fb.crt
```

## 2. Import it on the FlashBlade

Settings > Certificates > Array Certificates > Import, with the `.crt` and `.key`.

Name it `<realm>::realm-cert` (for example `se-prod-hub::realm-cert`). That is the name the
`flashblade_realm` role looks for (`fb_cert_name`), so re-running the playbook sees the certificate
and leaves it alone. Do not run the playbook with `fb_force_cert_regenerate=true`; it would replace
this certificate with a FlashBlade-generated one again.

If a certificate already has that name, replace it. Then check that the realm's TLS policy uses it.

## 3. Store the certificate in AWS Secrets Manager

tlshd (the `nfs-tls` chart) reads the certificate from `cluster/<cluster>/nfs-tls-ca`, as a plain
PEM string. Only the `.crt` goes to AWS:

```bash
aws secretsmanager create-secret --region us-east-1 \
  --name cluster/$REALM/nfs-tls-ca \
  --secret-string file://$REALM-fb.crt

# If the secret already exists:
aws secretsmanager put-secret-value --region us-east-1 \
  --secret-id cluster/$REALM/nfs-tls-ca \
  --secret-string file://$REALM-fb.crt
```

## 4. Point the cluster at it (oac-apps values)

- `nfs-tls.yaml`: set `ca.externalSecret.remoteKey: cluster/<cluster>/nfs-tls-ca`.
- `object-storage-proxy.yaml`: set `backend.verify: true` and paste the `.crt` contents into
  `backend.cacert`. Leave `backend.host` unset so that HAProxy checks the certificate against the IP
  it connects to.

## 5. Clean up

Once the FlashBlade import works, delete the `.key`. The FlashBlade holds the key, and rotating the
certificate means generating a new key anyway. The certificate expires after 730 days; to rotate it,
repeat these steps and update the secret and `backend.cacert`.
