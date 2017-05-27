### Excel-Orientation ###<br>
pathtoexceldocument=..\files\example\example.xlsx<br>
sheetname=Table<br>
#Every Index count begins with 1<br>
dateColumnIndex=1<br>
nameRowIndex=1<br>
nameColumnBeginIndex=2<br>
nameColumnEndIndex=5<br>
<br>
### Mapping ###<br>
#File with mapping entries<br>
pathtomappingdocument=../conf/mapping.txt<br>
<br>
### Important Tasks ###<br>
#These tasks should notify<br>
importanttasks=Tasktype1;Tasktype2<br>
<br>
#### MailAddresses ####<br>
#address of the administrator<br>
adminmail=info@kikkirej.net;greeny@jinou.de<br>
#address of the users, which should receive the <br>
ccmail=info@kikkirej.net;greeny@jinou.de<br>
<br>
### MailServer ###<br>
mailhost=server<br>
mailport=25<br>
mailfrom=mail@mail<br>
<br>
### MailTemplates ###<br>
#Alertmail for the case of an unreachable computer<br>
mailsubjectalert=Achtung: {TASK}<br>
mailtextalertpath=../files/templates/mail/alertMail.txt<br>
<br>
#Remindermail just as a reminder<br>
mailsubjectreminder=Erinnerung: {TASK}<br>
mailtextreminderpath=../files/templates/mail/reminderMail.txt<br>
<br>
#New User-Mail - This mail is for the case of a new user.<br>
mailsubjectunknownuser=Neuer Nutzer: {USER} ({TASK})<br>
mailtextunknownuserpath=../files/templates/mail/newUserMail.txt<br>