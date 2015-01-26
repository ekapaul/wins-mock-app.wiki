    <?php
         $servername = "us-cdbr-iron-east-01.cleardb.net";
         $username = "b7fa0a4d83edc7";
         $password = "629e0b8b";
         $db = "heroku_c46884f290c3951";

         $conn = mysql_connect($servername, $username, $password);
         mysql_select_db($db);


         $allrow = array();


         $body = @file_get_contents('php://input');
         $jarr = json_decode($body,true);
         print_r($jarr);

         for($i = 0; $i < sizeof($jarr); $i++){
                  $bssid = $jarr[$i]["bssid"]; 
                  $ssid = $jarr[$i]["ssid"];
                  $leveldb = $jarr[$i]["level"];
                  $levelnorm = $jarr[$i]["levelnorm"];
                  $session = $jarr[$i]["session"];
                  $acc_x = $jarr[$i]["acc_x"];
                  $acc_y = $jarr[$i]["acc_y"];
                  $acc_z = $jarr[$i]["acc_z"]; 

                  array_push($allrow, "('$bssid', \"$ssid\", $leveldb, $levelnorm, '$session', '$acc_x', '$acc_y', '$acc_z' )");
         }
         $allrow_str = implode(", ", $allrow);
         $QR="INSERT INTO rawdata (BSSID,SSID,level_dB, level_norm, session_tag, acceleration_x, acceleration_y, acceleration_z) VALUES $allrow_str";
         echo $QR;
         mysql_query($QR, $conn);
         mysql_close();
