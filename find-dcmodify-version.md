```
find ./samples/ -type f -exec dcmodify -nb -imt -ie -m "(0010,0010)=ANONIMOUS" -m "(0010,0020)=ANON000" -e "(0010,0021)" -m "(0010,1040)=ANONXXX" -e "(0010,2154)" -e "(0010,0030)" -m "(0008,0090)=DrANONIMOUS" -m "(0008,1048)=DrANONIMOUS" -m "(0008,1050)=DrANONIMOUS" -m "(0032,1032)=DrANONIMOUS" -m "(0008,0080)=ANONIMOUSHospital" -m "(0008,0081)=ViaANONIMOUS" -m "(0008,0050)" {} \;
```