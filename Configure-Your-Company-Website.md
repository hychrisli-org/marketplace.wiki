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

### Create the Following PHP functions  
You can take a look at this example [lib.php](https://github.com/hychrisli/web-app-php/blob/master/lib.php)  
Create a file ```lib.php```, or reuse similar PHP script. Add the following: 
```php
<?php
define('TIMEZONE', 'US/Pacific');        // new line
date_default_timezone_set(TIMEZONE);     // new line

function setUser($username){
  if (isset($username)) {
    setcookie("USER", $username);
  }
}

function getUsername()
{
  if ( isset($_COOKIE["USER"]))
    return $_COOKIE["USER"];
  else
    return "NULL";
}

function logVisit ($productId, $username){

  $DBUSER = getenv('MARKET_DB_USER');
  $DBPASS = getenv('MARKET_DB_PASS');
  $HOST = getenv('MARKET_HOST');

  $conn = new mysqli($HOST, $DBUSER, $DBPASS, 'marketplace');
  if ($conn->connect_error) {
    die("Connection failed:" . $conn->connect_error);
  }
  $conn->set_charset("utf8");
  $tz = (new DateTime('now', new DateTimeZone('US/Pacific')))->format('P');  // new line
  $conn->query("SET time_zone='$tz';");                                      // new line

  if ( ! isset($username) ) $username = getUsername();
  if ( $username !== "NULL") $username = "'$username'";

  $datetime = date('Y-m-d H:i:s');
  $sql = "INSERT INTO VISIT_LOG(productId, username, visitTs) VALUES($productId,$username,'$datetime');";
  $sql .= "UPDATE PRODUCT SET totVisits = totVisits + 1 where productId = $productId;";
  $conn->multi_query($sql);
  $conn->close();                                                           // new line
}

```  

### Add the Following to the Beginning of Every Product / Service Page  
You can take a look at this example [service-axles.php](https://github.com/hychrisli/web-app-php/blob/master/service-axles.php)  

```php
<?php include 'lib.php';
if ( isset($_GET['username'])) setUser($_GET['username']);
logVisit(<product Id number>, $_GET['username']);
?>
```  
Please refer to the section below and find the ```<product Id number>``` for your page. 

### Products and IDs
The number at the beginning of each row is the product Id number     
#### I San's Products
1. Tsum Tsum Ice Cream Set                    	 http://www.isanlam.net/index.php/tsum-tsum-ice-cream-set/                    
2. Tsum Tsum Easter Wreath                    	 http://www.isanlam.net/index.php/tsum-tsum-easter-wreath/                    
3. 4th Anniversary Box Set                    	 http://www.isanlam.net/index.php/4th-anniversary-box-set/                    
4. Chip & Dale Rescue Rangers Box Set         	 http://www.isanlam.net/index.php/chip-dale-rescue-rangers-box-set/           
5. D23 Expo 2018 Princess Tsum Set            	 http://www.isanlam.net/index.php/d23-expo-2018-princess-tsum-set/            
6. Peter Pan Box Set                          	 http://www.isanlam.net/index.php/peter-pan-box-set/                          
7. 2018 Tsum Tsum Valentine Set               	 http://www.isanlam.net/index.php/2018-tsum-tsum-valentine-set/               
8. Ariel Tsum Tsum Wedding Set                	 http://www.isanlam.net/index.php/ariel-tsum-tsum-wedding-set/                
9. Cinderella Tsum Tsum Wedding Set           	 http://www.isanlam.net/index.php/cinderella-tsum-tsum-wedding-set/           
10. Snow White Seven dwarfs Series Set         	 http://www.isanlam.net/index.php/snow-white-seven-dwarfs-series-set/         
11. Dumbo Circus                               	 http://www.isanlam.net/index.php/dumbo-circus/                               
12. 4th Anniversary Dumbo Cake House Plush Set 	 http://www.isanlam.net/index.php/4th-anniversary-dumbo-cake-house-plush-set/   
   
#### Zibo(Paw)'s Products
13. Ceiling Light Fixture 001                  	 http://litemech.com/cookie/ceiling1.php                                      
14. Ceiling Light Fixture 002                  	 http://litemech.com/cookie/ceiling2.php                                      
15. Ceiling Light Fixture 003                  	 http://litemech.com/cookie/ceiling3.php                                      
16. Ceiling Light Fixture 004                  	 http://litemech.com/cookie/ceiling4.php                                      
17. Ceiling Light Fixture 005                  	 http://litemech.com/cookie/ceiling5.php                                      
18. Ceiling Light Fixture 006                  	 http://litemech.com/cookie/ceiling6.php                                      
19. Ceiling Light Fixture 007                  	 http://litemech.com/cookie/ceiling7.php                                      
20. Ceiling Light Fixture 008                  	 http://litemech.com/cookie/ceiling8.php                                      
21. Ceiling Light Fixture 009                  	 http://litemech.com/cookie/ceiling9.php                                      
22. Ceiling Light Fixture 010                  	 http://litemech.com/cookie/ceiling10.php   
   
#### Chris's Products                                   
23. Axles                                      	 http://lamp.hychris.li/service-axles.php                                     
24. Bearings                                   	 http://lamp.hychris.li/service-bearings.php                                  
25. Wheels                                     	 http://lamp.hychris.li/service-wheels.php                                    
26. Freight Car Parts                          	 http://lamp.hychris.li/service-freight-car.php                               
27. Locomotive Parts                           	 http://lamp.hychris.li/service-locomotive.php                                
28. Engineered Products                        	 http://lamp.hychris.li/service-engineered.php                                
29. Locomotive Repair                          	 http://lamp.hychris.li/service-locomotive-repair.php                         
30. Rail Car Repair                            	 http://lamp.hychris.li/service-railcar-repair.php                            
31. Railway Consulting                         	 http://lamp.hychris.li/service-railway-consult.php                           
32. Railway Training                         	 http://lamp.hychris.li/service-training.php                                  
33. Contract Distribution                      	 http://lamp.hychris.li/service-contract-distr.php   
    
#### Amir's Products                         
34. Dota 2                                     	 http://gameseller.info/dota2.php                                             
35. League of Legends                          	 http://gameseller.info/leagueoflegends.php                                   
36. Modern Warfare 2                           	 http://gameseller.info/ModernWarfare2.php                                    
37. Modern Warfare 3                           	 http://gameseller.info/ModernWarfare3.php                                    
38. Black Ops 2                                	 http://gameseller.info/BlackOps2.php                                         
39. Black Ops 3                                	 http://gameseller.info/BlackOps3.php                                         
40. Sims 4                                     	 http://gameseller.info/sims4.php                                             
41. Destiny 2                                  	 http://gameseller.info/destiny2.php                                          
42. Far Cry 5                                  	 http://gameseller.info/farcry5.php                                           
43. World of Warcraft                          	 http://gameseller.info/WorldofWarcraft.php                                   
