## Using the gdcmanon tool for Anonymization

1. Create Certificates  (liverAnon= root of many dicom directories)
```
openssl genrsa -out private.pem
openssl req -new -key private.pem -x509 -days 365 -out certificate.pem
gdcmanon --certificate certificate.pem -r --continue -e  ~/Desktop/liver ~/Desktop/liverAnonReversable

gdcmanon -r --dumb  --remove 400,500 --remove 12,62 --remove 12,63    ~/Desktop/liverAnon ~/Desktop/liverAnonNonreversible
```
