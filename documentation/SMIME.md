

# Generate the certificate

```
export EMAIL_LOCAL=eric
export EMAIL_DOMAIN=meallier.fr
export EMAIL=${EMAIL_LOCAL}@${EMAIL_DOMAIN}

git clone https://github.com/polhenarejos/acme_email.git
cd acme_email

# Prepare environment
python3 -m venv venv
source venv/bin/activate
pip3 install .

# Excute challenge (with interaction to avoid password leaks)
python cli.py cert -e $EMAIL --config-dir . --work-dir . --logs-dir . --usage digitalSignature --usage keyEncipherment --agree-tos --contact eric@meallier.fr 
```

# In thunderbird, Account Settings/End to End encryption/Manage S/MIME Certificates

* Your certificate => pfx file locate in live folder
* Authorities => ca.pem


# In DNS server


* Record

```
hashName=`echo -n ${EMAIL_LOCAL} | sha256sum | awk '{print $1}' | cut -c1-56`
RECORD="${hashName}._smimecert"
```

* Value

```
cd live/${EMAIL_LOCAL}_${EMAIL_DOMAIN}
# Convert the certificate to der format
openssl x509 -outform der -in cert.pem -out CERTIFICATE.der
# Ouput der certificate in hexa
VALUE=`xxd -p -c 1000000 CERTIFICATE.der`
```

* Add an SMIMEA record with 3 0 0 options and the hexa certificate as value

```
echo "${RECORD} 7200  IN SMIMEA 3 0 0 ${VALUE}"
```

# References:

- Explanations: https://incenp.org/notes/2015/keys-in-dns.html
- Generation: https://www.co.tt/smimea.cgi
- DNS Control: https://docs.dnscontrol.org/language-reference/domain-modifiers/smimea
- Because of the signing chain, you have to add the CA certificate manually in thunderbird: https://github.com/polhenarejos/acme_email/issues/10
