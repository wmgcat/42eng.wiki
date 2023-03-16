1. install nodejs and npm packet:
```sh
  npm install -g http-server
```
2. create ssl sertificates in the game folder:
```sh
  openssl genrsa 2048 > key.pem
  openssl req -x509 -days 365 -new -key key.pem -out cert.pem
  # added your info...
```
3. create sh script or run command:
```sh
  http-server --ssl -c-1 -p 4242 -a 127.0.0.1
```
4. connect to website https://127.0.0.1:4242