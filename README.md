## Lama

````
wget -q https://raw.githubusercontent.com/kayu55/boot/main/botvpn/install.sh && chmod +x install.sh && ./install.sh
````
## Instal 2 baru

````
wget -q https://raw.githubusercontent.com/kayu55/boot/main/botvpn/install1.sh && chmod +x install1.sh && ./install1.sh
````

## Backup

````
cat >/etc/cron.d/backup_sellvpn <<'EOF'
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
0 7 * * * root /usr/bin/backup_sellvpn
EOF
````

````
chmod +x /usr/bin/backup_sellvpn
````

````
chmod +x /usr/bin/sellvpn
````

````
service cron restart
````


## Auto-start on reboot
````
npm install -g pm2
````
````
pm2 start ecosystem.config.js
````
````
pm2 save && pm2 startup
````

````
pm2 startup
````
````
pm2 save
````

## gnti api
````
const checkPaymentUrl
````

*Iyo, bener! Kui tok wes cukup bro!* ✅

Tapi tak tambahi 1 baris gawe jaga-jaga nek file anyar e error, ben iso balekno:
````
cd /root/BotVPN2
cp app.js app.js.bak
wget -O app.js https://raw.githubusercontent.com/kayu55/boot/main/botvpn/app.js
systemctl restart bot.service
````
Kui tok. Wes beres.

*Ojo lali:*
- Ojo `nohup` maneh
- Ojo `pm2` maneh
- Ojo `pkill` maneh

Nek `app.js` anyar e jebul error, balekno ngene:
````
cd /root/BotVPN2
cp app.js.bak app.js
systemctl restart bot.service
````
Wes, simpen printah iki. Laen kali ganti `app.js` mung kui tok, 10 detik beres, bot gak bakal dobel maneh!
````
systemctl restart bot.service
sleep 3
systemctl status bot.service --no-pager | head -10
````

````
systemctl enable bot.service
````
### Cerate js
````
cd /root/BotVPN2 && wget -O modules/create.js https://raw.githubusercontent.com/kayu55/BotVPN2/main/modules/create.js && systemctl restart bot.service && sleep 3 && grep -c "2087" modules/create.js && systemctl status bot.service --no-pager | head -3
````
### edit web html multipat
````
rm -f /home/vps/public_html/index.html
nano /home/vps/public_html/index.html
````

````
cp /var/www/html/index.html /home/vps/public_html/index.html
````

````
cat > /var/www/html/index.html << 'EOF'
... paste HTML toko sampean neng kene ...
EOF
````

````
ls -lh /var/www/html/index.html
````

````
cp /var/www/html/index.html /home/vps/public_html/index.html
systemctl restart nginx haproxy
curl -s http://www.aryablitar.com | head -5
````
### fix stelah upray multipat
````
cat > /root/fix-web.sh <<'FIX_EOF'
#!/bin/bash
echo "=== 1. Gawe Nginx Web port 8003 ==="
cat > /etc/nginx/conf.d/web.conf <<'NGINX_WEB'
server {
  listen 8003;
  server_name _;
  root /var/www/html;
  index index.html index.htm;
  location / {
    try_files $uri $uri/ =404;
  }
}
NGINX_WEB
nginx -t && systemctl reload nginx

echo "=== 2. Backup HAProxy ==="
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak-web-$(date +%H%M)

echo "=== 3. Tambah backend nginx-web (nek durung ono) ==="
grep -q "backend nginx-web" /etc/haproxy/haproxy.cfg || cat >> /etc/haproxy/haproxy.cfg <<'HAPROXY_WEB'

backend nginx-web
  mode http
  balance leastconn
  server web1 127.0.0.1:8003 check maxconn 5000
HAPROXY_WEB

echo "=== 4. Patch frontend multiport (TCP 80) ==="
python3 <<'PY'
import pathlib
p = pathlib.Path("/etc/haproxy/haproxy.cfg")
t = p.read_text()

# Tambah ACL web neng frontend multiport, sakdurunge use_backend ssh-ws-tcp
old = "  acl is-vray-tcp req.hdr(Sec-WebSocket-Key) -m found\n  use_backend ssh-ws-tcp if HTTP !is-vray-tcp"
new = """  acl is-vray-tcp req.hdr(Sec-WebSocket-Key) -m found
  acl is-web-host-tcp req.hdr(Host) -i www.aryablitar.com aryablitar.com
  use_backend recir_http if HTTP is-web-host-tcp
  use_backend ssh-ws-tcp if HTTP !is-vray-tcp"""
if old in t and "is-web-host-tcp" not in t:
    t = t.replace(old, new)

# Tambah ACL web neng frontend multiports (HTTP)
old2 = "  acl is-vray hdr(Sec-WebSocket-Key) -m found"
new2 = """  acl is-vray hdr(Sec-WebSocket-Key) -m found
  acl is-web-host hdr(Host) -i www.aryablitar.com aryablitar.com
  acl is-web-path path / /index.html /index.htm"""
if old2 in t and "is-web-host hdr" not in t:
    t = t.replace(old2, new2)

# Tambah routing web sakdurunge use_backend nginx-bebas
old3 = "  use_backend nginx-bebas if is-vray"
new3 = """  use_backend nginx-web if is-web-host !is-vray
  use_backend nginx-web if is-web-path !is-vray
  use_backend nginx-bebas if is-vray"""
if old3 in t and "nginx-web if is-web-host" not in t:
    t = t.replace(old3, new3)

p.write_text(t)
print("PATCH OK")
PY

echo "=== 5. Cek + Restart ==="
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart haproxy
sleep 2
echo "--- TES ---"
echo -n "Web 8003: "; curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8003/
echo -n "Web via 80 Host www: "; curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:80/ -H "Host: www.aryablitar.com"
echo -n "VMESS via 80: "; curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:80/ngawur -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" -H "Sec-WebSocket-Version: 13"
echo "WES - WEB + MULTIPATH URIP"
FIX_EOF
chmod +x /root/fix-web.sh
bash /root/fix-web.sh
````
### web html 2 no multipath
````
cat > /root/fix-web.sh <<'EOF'
#!/bin/bash
mkdir -p /var/www/html
cat > /var/www/html/index.html <<'HTML'
<!DOCTYPE html>
<html lang="id"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ARYA BLITAR</title>
<style>body{margin:0;font-family:Arial,sans-serif;background:#0f172a;color:#fff;display:flex;min-height:100vh;align-items:center;justify-content:center;text-align:center}h1{font-size:42px;margin:0;color:#22c55e}p{color:#cbd5e1}.box{padding:30px}</style>
</head><body><div class="box"><h1>ARYA BLITAR</h1><p>Server Online</p><p>www.aryablitar.com</p></div></body></html>
HTML
chown -R www-data:www-data /var/www/html
chmod 644 /var/www/html/index.html

# Route www.aryablitar.com -> nginx 81, liyane tetep SSH/Xray
if ! grep -q "is-web-arya" /etc/haproxy/haproxy.cfg; then
python3 - <<'PY'
p="/etc/haproxy/haproxy.cfg"
s=open(p).read()
s=s.replace(
"    acl is-connect method CONNECT",
"    acl is-web-arya hdr(host) -i www.aryablitar.com aryablitar.com\n    acl is-connect method CONNECT")
s=s.replace(
"    use_backend ssh-ws if is-connect",
"    use_backend nginx-web if is-web-arya\n    use_backend ssh-ws if is-connect")
s += """
backend nginx-web
    mode http
    option forwardfor
    server nginx1 127.0.0.1:81 check maxconn 1000
"""
open(p,"w").write(s)
PY
fi

# Ben awet sakwise upray maneh: simpen index e
cp -f /var/www/html/index.html /root/index-arya.html
nginx -t && haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart nginx haproxy
sleep 1
curl -s -o /dev/null -w "NGINX 81: %{http_code}\n" http://127.0.0.1:81/
curl -sk -o /dev/null -w "WEB HTTPS: %{http_code}\n" https://www.aryablitar.com/
EOF
chmod +x /root/fix-web.sh
bash /root/fix-web.sh
````
````
cat > /root/fix-web2.sh <<'EOF'
#!/bin/bash
if ! grep -q "is-web-bug" /etc/haproxy/haproxy.cfg; then
python3 - <<'PY'
p="/etc/haproxy/haproxy.cfg"
s=open(p).read()
# HTTPS: neng bug-sni-terminator
s=s.replace(
"    acl is-ssh-payload payload(0,7) -m bin 5353482d322e30",
"    acl is-ssh-payload payload(0,7) -m bin 5353482d322e30\n    acl is-web-bug req.hdr(host) -i www.aryablitar.com aryablitar.com")
s=s.replace(
"    use_backend ssh-ws-tcp if is-ssh-payload\n    use_backend recir_http if is-vray-bug",
"    use_backend ssh-ws-tcp if is-ssh-payload\n    use_backend recir_http if is-web-bug\n    use_backend recir_http if is-vray-bug")
# HTTP 80: neng multiport
s=s.replace(
"    acl is-vray-tcp req.hdr(Sec-WebSocket-Key) -m found",
"    acl is-vray-tcp req.hdr(Sec-WebSocket-Key) -m found\n    acl is-web-tcp req.hdr(host) -i www.aryablitar.com aryablitar.com")
s=s.replace(
"    use_backend ssh-ws-tcp if HTTP !is-vray-tcp",
"    use_backend recir_http if is-web-tcp\n    use_backend ssh-ws-tcp if HTTP !is-vray-tcp")
open(p,"w").write(s)
PY
fi
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart haproxy
sleep 1
curl -s -o /dev/null -w "WEB HTTP: %{http_code}\n" http://www.aryablitar.com/
curl -sk -o /dev/null -w "WEB HTTPS: %{http_code}\n" https://www.aryablitar.com/
curl -s -o /dev/null -w "VLESS 80: %{http_code} (101=bener)\n" -m 5 http://127.0.0.1:80/vless -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" -H "Sec-WebSocket-Version: 13"
EOF
bash /root/fix-web2.sh
````
````
rm -f /var/www/html/index.html
nano /var/www/html/index.html
````
