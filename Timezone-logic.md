Function US(){ //America/New_York
$date = new DateTime('2018-10-01 10:34:48', new DateTimeZone('America/New_York'));
echo ($date->getTimestamp() + $date->getOffset()).'<br />';
}

Function EU(){ //Europe/Amsterdam
$date = new DateTime(null, new DateTimeZone('Europe/Amsterdam'));
echo ($date->getTimestamp() + $date->getOffset()).'<br />';
}

Function IN(){ //Asia/Kolkata
$date = new DateTime(null, new DateTimeZone('Asia/Kolkata'));
echo ($date->getTimestamp() + $date->getOffset()).'<br />';
}
DF();
US();
EU();
IN();



////////////////////////////WORDKED
Function US(){ //America/New_York
date_default_timezone_set('America/New_York'); 
$date = '2018-10-08 17:00:00';
$unixdatetime = DateTime::createFromFormat('Y-m-d H:i:s', $date)->getTimestamp();
echo $unixdatetime.'<br>';
}

Function IND(){ //America/New_York
date_default_timezone_set('Asia/Kolkata'); 
$date = '2018-10-01 17:00:00';
$unixdatetime = DateTime::createFromFormat('Y-m-d H:i:s', $date)->getTimestamp();
echo $unixdatetime.'<br>';
}

Function DF(){ //UTC
  date_default_timezone_set('UTC'); 
$date = '2018-10-01 17:00:00';
$unixdatetime = DateTime::createFromFormat('Y-m-d H:i:s', $date)->getTimestamp();
echo $unixdatetime;
}

US();
IND();
DF();
