### Add Environment Variables to Apache2 
1. Go to directory ```cd /etc/apache2```
2. Open and Edit ```envvars``` file (e.g. ```sudo vi envars``` in Ubuntu)  
3. Append the following: 
```
export MARKET_HOST=<Ask Chris>
export MARKET_DB_USER=<Ask Chris>
export MARKET_DB_PASS=<Ask Chris>
```
4. Restart apache2 (e.g. ```sudo service apache2 restart``` in Ubuntu)


