## Allgemeine Einstellungen
Einstellung | Beschreibung | Typ | Standard
-- | -- | -- | --
activitytracker_groups | Berücksichtigte Usergruppen | groupselect | 1
activitytracker_applicationgroup | Gruppe für Bewerber | groupselect | 2
activitytracker_excludeduid | Ausgeschlossene User (Kommagetrennt) | text | 0
activitytracker_ingame | Foren fürs Ingame (Elternforum reicht) | forumselect | 0
activitytracker_archiv | Archiv-Foren | forumselect | 0
activitytracker_fidexcluded | Ausgeschlossene Foren | forumselect | 4
activitytracker_scenereminder | Szenenerinnerung aktivieren? | yesno | 1
activitytracker_scenereminder_days | Szenenerinnerung nach X Tagen | numeric | 0

## Blacklist Einstellungen
Einstellung | Beschreibung | Typ | Standard
-- | -- | -- | --
activitytracker_bl | Blacklist aktivieren? | yesno | 0
activitytracker_bl_activ | Blacklist aktuell sichtbar? | yesno | 0
activitytracker_bl_guest | Gäste dürfen BL sehen? | yesno | 0
activitytracker_bl_turnus | Erscheinungs-Turnus (weekly, 2weekly, monthly, particular, manuel) | radio | monthly
activitytracker_bl_turnus_day | Start-Tag für Turnus (z. B. 1) | numeric | 1
activitytracker_bl_turnus_particular | Bestimmte Monate auswählen (1–12) | select | 1
activitytracker_bl_deadline | Frist in Tagen | numeric | 7
activitytracker_bl_autooff | Automatische Deaktivierung nach Deadline? | yesno | yes
activitytracker_bl_duration | Zeitraum zur Prüfung (month, week, days) | radio | month
activitytracker_bl_duration_days | Bei days: Anzahl Tage | numeric | 92
activitytracker_bl_type | Berücksichtigung: pro Szene oder letzter Ingame-Post? | radio | scene
activitytracker_bl_noscenes | Verhalten bei keiner offenen Szene (0=BL,1=normal,2=gesondert) | radio | 1
activitytracker_bl_noscenes_days | Gesonderter Zeitraum (Tage) | numeric | 1
activitytracker_bl_applicationduration | Frist für Steckbrief-Einreichung (Tage) | numeric | 21
activitytracker_bl_einreichung | Methode der Steckbrief-Einreichung (stecki_anders, stecki_risu, stecki_thread) | radio | reg
activitytracker_bl_ingamestart | Gesonderte Frist für Ingame-Start? | yesno | 1
activitytracker_bl_ingamestart_days | Ingame-Start Frist (Tage) | numeric | 14
activitytracker_bl_wobdate | WoB-Datum Berechnung (reg, risu_reg, thread, ales_wob) | radio | reg
activitytracker_bl_wobdate_thread | Forum-ID für WoB (bei Thread-Auswahl) | forumselect | 0
activitytracker_bl_away | Abwesenheit beachten? | yesno | 1
activitytracker_bl_noaway | Sonderregel trotz Abwesenheit? | yesno | 1
activitytracker_bl_noaway_days | Tage bis Sonderregel greift | numeric | 91
activitytracker_bl_reminder | Index-Warnung vor BL? | yesno | 1
activitytracker_bl_reminder_isonbl | Hinweis bei aktueller BL? | yesno | 1
activitytracker_bl_alert | Benachrichtigung (auto, button, none) | radio | none
activitytracker_bl_alerttype | Art der Benachrichtigung (mail, pm) | radio | mail
activitytracker_bl_reminder_stroke | User dürfen sich streichen? | yesno | 1
activitytracker_bl_reminder_stroke_count | Anzahl Streichungen pro User | numeric | 1
activitytracker_bl_reminder_stroke_reset | Reset nach X Tagen | numeric | 365
activitytracker_bl_tracker | Szenentracker (kein, risu, sparks2, sparks3, ales, lara) | radio | 1
activitytracker_bl_tracker_order | Reihenfolge der Teilnehmer beachten? | yesno | 1

## Whitelist Einstellungen
Einstellung | Beschreibung | Typ | Standard
-- | -- | -- | --
activitytracker_wl | Whitelist aktivieren? | yesno | 1
activitytracker_wl_guest | Gäste dürfen WL sehen? | yesno | 0
activitytracker_wl_activ | WL aktuell aktiv und sichtbar? | yesno | 0
activitytracker_wl_deadline | Rückmeldefrist in Tagen | numeric | 7
activitytracker_wl_turnus_day | Start-Tag für Turnus | numeric | 1
activitytracker_wl_turnus | Turnus (weekly, 2weekly, monthly, manuel) | radio | monthly
activitytracker_wl_autooff | Automatische Deaktivierung nach Frist? | yesno | yes
activitytracker_wl_regulations | Gibt es Rückmelde-Regeln? | yesno | 0
activitytracker_wl_regulations_type | Art der Regel (bl, ownpost, ownscene) | radio | bl
activitytracker_wl_regulations_days | Tage für Posts/Szenen | numeric | 30
activitytracker_wl_reminder | Index-Warnung bei aktiver WL? | yesno | 1

## Eisliste Einstellungen
Einstellung | Beschreibung | Typ | Standard
-- | -- | -- | --
activitytracker_ice | Eisliste aktivieren? | yesno | 1
activitytracker_bl_iceplugin | Ist das Icelist-Plugin von little-evil-genius aktiv? | yesno | 0
activitytracker_bl_characterstatus | Wird Risuenas Characterstatus-Plugin genutzt? | yesno | 0
activitytracker_ice_duration | Dauer auf Eis (Tage) | numeric | 90
activitytracker_ice_lock | Sperre für erneutes Einfrieren (Tage) | numeric | 365
activitytracker_ice_lock_days | Zeitraum für Sperre (Tage) | numeric | 365
activitytracker_ice_type | Begrenzung (none, anzahl, percent_plus, percent_minus) | radio | none


