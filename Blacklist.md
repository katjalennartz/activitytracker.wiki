## Einstellungen
kommt
## Auflistung Blacklist Array
Hier die Struktur des Arrays, mit dem dem Blacklist arbeitet, bzw. welche Daten in die DB gespeichert werden


**User ist angenommen, aber noch kein Ingameeinstieg**. 

          $blacklistarray[$uid]['reason'] = "noingamestart";
          $blacklistarray[$uid]['wobdate'] = $wob; Datum des WOBs
          $blacklistarray[$uid]['daysdiff'] = $diff_days; Differenz WOB date zu Datum der Blacklist

**User ist angenommen, alle Szenen im Ingame zu alt - Blacklist pro Charakter**.    

           $blacklistarray[$uid]['reason'] = "tooldscenes";
           $blacklistarray[$uid]['lastpsotdate'] = $lastpost_datetime;
           $blacklistarray[$uid]['daysdiff'] = $diff_days;
           $blacklistarray[$uid]['tid'] = $ingame_lastpost['tid'];

**User ist angenommen, alle Szenen im Ingame zu alt - Blacklist pro Szene**.   

           $blacklistarray[$uid][$tid]['reason'] = "tooldscenes";
           $blacklistarray[$uid][$tid]['lastpostdate'] = $lastpost_datetime;
           $blacklistarray[$uid][$tid]['postdata'] = $post;
           $blacklistarray[$uid][$tid]['tid'] = $post['tid'];  


**User ist angenommen, alle Szenen im Ingame und archiv zu alt - Blacklist pro Charakter**.   

           $blacklistarray[$uid][$tid]['reason'] = "tooldscenes";
           $blacklistarray[$uid][$tid]['lastpostdate'] = $lastpost_datetime;
           $blacklistarray[$uid][$tid]['postdata'] = $post;
           $blacklistarray[$uid][$tid]['tid'] = $post['tid'];  