HTTPS certificates bind a public key (e.g. an RSA key) to a name (e.g. hkn.eecs.umich.edu). If the name is mismatched, you will get a certificate error. For example serving a cert for hkn.eecs.umich.edu, but accessing it via a `localhost` URL or a temporary URL (e.g. `hkn-new.eecs.umich.edu`) will cause a certificate error.

### Getting a Certificate

Michigan lets you get certificates for subdomains of `umich.edu` for free, at https://webservices.itcs.umich.edu/. To get a certificate, you need a CSR (certificate signing request). To get a CSR, you need a public and private key. Note that we probably already have a public and private key pair, stored in `/etc/nginx/ssl`.

Making a key:
```
$ openssl genrsa -b 2048 -out hkn.key
```
This stores the key in a file called `hkn.key`. You might also see the extension `.pem` used here. If you already have a key, skip this step. Don't set a password on the key.

Making a CSR:
```
$ openssl req -new -sha256 -key hkn.key -out hkn.req
```
This will save the request to `hkn.req`. It will ask you some questions about names, etc. Put in the domain name you want as the Subject/Common Name. Follow any instructions on the UMich website for other fields. You'll likely need to set state as `Michigan`, not `MI`.

Then, you'll likely have to paste the CSR into your web browser. To view the contents, just run `cat hkn.req`. It's just a text file.

They will give you a certificate back. Download the file and save it as `hkn.cert` or `hkn.pem` or `hkn.crt` or whatever suits your fancy. Also download the "intermediate" certificate (the certificate that signed the HKN certificate), and save it as `intermediate.pem` or `onetrust.pem` (name of the company). Then, concatenate the two certificates and save that as a single file.
```
$ cat hkn.cert intermediate.cert > hkn.chain
```
Set up nginx to serve the `hkn.chain` file as it's certificate, and to use `hkn.key` as the key. See the nginx page for details.

Store all the keys / certs / etc. in `/etc/nginx/ssl`. Make the folder owned by root and only readable by root:
```
$ sudo -s
# chown -R root:root /etc/nginx/ssl
# chmod 700 /etc/nginx/ssl 
# chmod 600 /etc/nginx/ssl/*
```