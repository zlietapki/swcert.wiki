SSL Ubuntu >=18.04 (openssl 1.1.1)
================================

```bash
dd if=/dev/urandom of=~/.rnd bs=256 count=1 # run once. init your .rnd
```

Create Root CA (once)
=====================

```bash
mkdir ~/.swcert/ca -p
mkdir ~/.swcert/cert/list.d -p
```

```bash
openssl genrsa > ~/.swcert/ca/swcert_CA.key
openssl req -x509 -new -nodes -sha256 -days 10000 -subj "/CN=First Galactic Empire/O=Death Star/OU=New Order IT Dept" -key ~/.swcert/ca/swcert_CA.key > ~/.swcert/ca/swcert_CA.crt
```

Let OS trust your Root CA (wget, curl)
--------------------------------------

```bash
sudo mkdir /usr/local/share/ca-certificates/extra -p
sudo cp ~/.swcert/ca/swcert_CA.crt /usr/local/share/ca-certificates/extra/
sudo update-ca-certificates --fresh
```

Let browsers trust your Root CA
-------------------------------

Modern browsers use own CA storage

### Auto install

```bash
sudo apt install libnss3-tools -y
```

```bash
cat << 'END' >> import_ca_browsers.sh
certfile="~/.swcert/ca/swcert_CA.crt"
certname="swcert"

for certDB in $(find ~/ -name "cert9.db")
do
    certdir=$(dirname ${certDB});
    certutil -A -n "${certname}" -t "TCu,Cu,Tu" -i ${certfile} -d sql:${certdir}
done
END

source import_ca_browsers.sh
```

### Manual (Windows with virualbox Linux inside)

Chrome  

<chrome://settings/certificates> -> Authorities -> Import -> swcert_CA.crt  

Firefox  

<about:preferences#privacy> -> View ceritificates -> Authorities -> Import -> swcert_CA.crt  

Create multi domain certificate
===============================

Example domain `localhost`

```bash
touch ~/.swcert/cert/list.d/localhost
```

```bash
echo 'subjectAltName='$(ls .swcert/cert/list.d/ | sed 's/^/DNS:/' | xargs echo | sed 's/ /,/g') > ~/.swcert/san
openssl req -newkey rsa:2048 -nodes \
    -keyout ~/.swcert/cert/swcert.key \
    -subj "/CN=Outer Rim/O=Tatooine/OU=Skywalker Ltd" > ~/.swcert/cert/swcert.csr
openssl x509 -req \
    -extfile ~/.swcert/san \
    -CAcreateserial -days 10000 \
    -CA ~/.swcert/ca/swcert_CA.crt \
    -CAkey ~/.swcert/ca/swcert_CA.key \
    -in ~/.swcert/cert/swcert.csr \
    -out ~/.swcert/cert/swcert.crt
```

Want add more domains? Just

```bash
touch ~/.swcert/cert/list.d/some.lan
touch ~/.swcert/cert/list.d/*.other.lan
```

and repeat previous step

Test
----

```bash
openssl x509 -text -noout < ~/.swcert/cert/swcert.crt
```

and repeat

Install cert to Nginx
=====================

```bash
sudo mkdir /etc/nginx/ssl -p
sudo cp ~/.swcert/cert/swcert.key /etc/nginx/ssl/
sudo cp ~/.swcert/cert/swcert.crt /etc/nginx/ssl/
```

```bash
# sudo nano /etc/nginx/sites-enabled/default
listen 443 ssl http2;
ssl_certificate_key /etc/nginx/ssl/swcert.key;
ssl_certificate /etc/nginx/ssl/swcert.crt;
```

```bash
sudo nginx -t && sudo service nginx reload
```

Test
----

```bash
curl -v https://localhost
```

Usefull
=======

Script for all above
--------------------

<https://github.com/zlietapki/swcert>

swcert can:

- create root CA and multidomain certs for local usage
- import CA to local browsers
- install new cert for Nginx

File extensions
---------------

### Encodings

.DER - Distinguished Encoding Rules. Binary format  
.PEM - Privacy Enhanced Mail. Text format  

### Types

.CRT - CeRTificate. Linux type. Encoded as DER or PEM  
.CER - CERtificate. Microsoft type. Encoded as DER or PEM  
.KEY - for both public and private PKCS#8 keys. Encoded as DER or PEM  
.CSR - Certificate Signing Request. First step to obtain domain cert from Root cert (CA). Consists of key and some info  

.CER can be converted to .CRT and vise versa with same encoding. CER(PEM) = CRT(PEM), CER(DER) = CRT(DER)  

openssl
-------

### Multi domains and wildcard

It is possible to create multi domain cert and use wildcards  
Up to 2000 domains can be added to one cert  

```bash
openssl x509 -req -extfile <(printf "subjectAltName=DNS:my.lan,DNS:*.my.lan,DNS:myother.lan") -CAcreateserial -days 10000 -CA ~/.swcert/ca/swcert_CA.crt -CAkey ~/.swcert/ca/swcert_CA.key < ~/.swcert/cert/swcert.csr > ~/.swcert/cert/swcert.crt
```

`<` can be changed to `-in`  
`>` can be changed to `-out`  

### Check key

```bash
openssl rsa -check < swcert.key
```

### View CSR Cerificate Request

```bash
openssl req -text -noout -verify < ~/.swcert/cert/swcert.csr
```

### View Certificate PEM encoded

```bash
openssl x509 -text -noout < ~/.swcert/cert/swcert.crt
```

### View Certificate DER encoded

```bash
openssl x509 -inform der -text -noout < certificate.der
```

### PEM to DER

```bash
openssl x509 -outform der < my_lan.crt > my_lan.crt.der
```

### DER to PEM

```bash
openssl x509 -inform der -outform pem < cert.der.crt > cert.pem.crt
```

### Verify Certificate was signed by CA

```bash
openssl verify -verbose -CAfile zloy_CA.crt my_lan.crt
```

Linux stuff
-----------

```bash
/etc/ssl/certs # all Root certs (CA) are here
/etc/ssl/certs/ca-certificates.crt # all certs concatenated
sudo update-ca-certificates # create symlinks at /etc/ssl/certs for new certs
sudo update-ca-certificates --fresh # remove symlinks from /etc/ssl/certs and recreate them
```

certutil
--------

Browsers root CA database  
<https://www.systutorials.com/docs/linux/man/1-certutil/>  

### Install

```bash
sudo apt install libnss3-tools
```

```bash
certutil -N -d folder/ --empty-password # create new DB
certutil -N -d folder/ # create new DB with password
certutil -L -d sql:<db_dir> # list certs
certutil -A -n "My Cert" -t "TC,C,T" -d sql:. -i /home/asd/my_certs/root/zloy_CA.crt # add cert
certutil -D -n '<root_ca_name>' -d . # delete cert
certutil --rename -n 'old_name' --new-n 'new_name' -d . # rename cert
```

### Validate

```bash
certutil -V -n '<cert_CA_nickname>' -u V -d sql:.
```

Links
=====

<https://git.coolaj86.com/coolaj86/ssl-root-cas.js>  
<https://gist.github.com/fntlnz/cf14feb5a46b2eda428e000157447309>  
<https://www.digitalocean.com/community/tutorials/openssl-essentials-working-with-ssl-certificates-private-keys-and-csrs>  
<https://support.ssl.com/Knowledgebase/Article/View/19/0/der-vs-crt-vs-cer-vs-pem-certificates-and-how-to-convert-them>  
<https://www.freecodecamp.org/news/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec/>  
Browser control <https://thomas-leister.de/en/how-to-import-ca-root-certificate/>  
<https://security.stackexchange.com/questions/74345/provide-subjectaltname-to-openssl-directly-on-the-command-line>  
<https://geekflare.com/local-dev-environment-ssl/>  
<https://github.com/FiloSottile/mkcert>  
<https://comodosslstore.com/resources/what-is-a-san-certificate/>  
