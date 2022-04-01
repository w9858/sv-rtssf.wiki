# sv-relefra

1. **Install Python** 3.7 or higher.

[Download Python](https://www.python.org/downloads/)

And install protocol-buffer, sanic library. type on your computer cmd.

```
python -m pip install protobuf sanic
```

2. **Download codes** from ‣

[https://github.com/w9858/sv-rtssf](https://github.com/w9858/sv-rtssf)

If you don’t know about git, select Download as ZIP.

3. **Download resource files** from

[3.36 GB file on MEGA](https://mega.nz/file/FRUQlI5b#yT4nrN9t6P-5mDsD3cJXRp0s3oOZSlFMrhn1lScUwrE)

Decompress it on/img/

4. **Downdload certificate file** from

[9.6 KB file on MEGA](https://mega.nz/file/tcNQzTaL#-uNAUlJ8Qs6vbo6svLq74QHHQ0v2OiCsNumn61guxLU)

decompress it on /cert/ and import certificate on your device.

(If you don't want to download it, you can create your own ca certificate. CN, or SAN will be *.relefra,jp)

5. **Edit hosts** on your devices.

If your device is rooted, use magisk system-less hosts, and adaway app. (or edit hosts file yourself)

If your device isn’t rooted, use this apps instead.

[https://github.com/x-falcon/Virtual-Hosts](https://github.com/x-falcon/Virtual-Hosts)

[https://github.com/IngoZenz/personaldnsfilter](https://github.com/IngoZenz/personaldnsfilter)

[(No root) Hosts Go - Apps on Google Play](https://play.google.com/store/apps/details?id=dns.hosts.server.change)

Redirect two domain to your computer IP.

- img.relefra.jp
- api.relefra.jp

```
127.0.0.1 localhost
[YOUR IP] api.relefra.jp
[YOUR IP] img.relefra.jp
```

6. Download modified apk on your device.

[75.53 MB file on MEGA](https://mega.nz/file/ARlBCQAK#bJYLZf5bVXemapmZyT0YcHJuLZyewSwERq9mch5rpxI)

- This apk will trust user imported certificate on your device. And disabled encrypt request, response body.
- ARM64 only
7. Open app.py on your computer and enjoy it.

Tip: change app.py if you want see old events. Epoch Unix timestamp will needed.

```python
response.headers['X_TIMESTAMP'] = ???
# ex. yyyi collabo timestamp is 1560146340
```