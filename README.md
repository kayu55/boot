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
### edit web html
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
