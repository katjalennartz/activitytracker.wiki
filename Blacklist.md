## Auflistung Blacklist Array
Hier die Struktur des Arrays, mit dem dem Blacklist arbeitet, bzw. welche Daten in die DB gespeichert werden


### User ist angenommen, aber noch kein Ingameeinstieg
          $blacklistarray[$uid]['reason'] = "noingamestart";
          $blacklistarray[$uid]['wobdate'] = $wob; Datum des WOBs
          $blacklistarray[$uid]['daysdiff'] = $diff_days; Differenz WOB date zu Datum der Blacklist
