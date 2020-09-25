## And then A Miracle Happens 
_Hopefully I quoted the line from [Tobias Oetiker's](https://github.com/oetiker) [MRTG](https://github.com/oetiker/mrtg) make file correctly. While it may not be verbatim the spirit of the message I received has traveled with me since the backroom of the ISP I was working for the day I read it._
_This is an implied step in the implementation process._

 
## Pre-Requisites

**Your ServiceNow URL**
 * This is the ServiceNow Instance URL The handler uses the ServiceNow Glide API to create the incident. I recommend that users create an account on [https://developer.servicenow.com/](https://developer.servicenow.com/) to begin integration testing/development.
 * In the handler edit all occurrences of `$url = 'https://<snowurl>/api/now/table/incident';` replacing <snowurl> with the correct value.

**ServiceNow Credentials**
 * In the handler edit all occurrences of `$uname = "<snowusername>";` and `$upass = "<snowpassword>";` replacing `<snowusername>` and `<snowpassword>` with the correct values.

**Nagios MySQL Credentials**
 * In the handler all mysql credential as those of the default NagiosXI install. 
 * Update all instances of `$link = mysqli_connect("<hostname/localhost>", "root", "nagiosxi", "nagios");` with any changes needed for your environment.

## Configure the Handler on NagiosXI Server
1. Upload the handler to the `/usr/local/nagios/libexec` directory
2. `chmod +x nagiosxi-snow-hander.php`
3. chown the script to `nagios:nagios`
4. Enable needed macros within NagiosXI

## Create the nagiosxi-snow-handler command in NagiosXI

`/usr/bin/php /usr/local/nagios/libexec/nagiosxi-snow-handler.php --handler-type=service --host="$HOSTNAME$" --service="$SERVICEDESC$" --hostaddress="$HOSTADDRESS$" --hoststate=$HOSTSTATE$ --hoststateid=$HOSTSTATEID$ --hosteventid=$HOSTEVENTID$ --hostproblemid=$HOSTPROBLEMID$ --servicestate=$SERVICESTATE$ --servicestateid=$SERVICESTATEID$ --lastservicestate=$LASTSERVICESTATE$ --lastservicestateid=$LASTSERVICESTATEID$ --lastserviceeventid=$LASTSERVICEEVENTID$ --lastserviceproblemid=$LASTSERVICEPROBLEMID$ --servicestatetype=$SERVICESTATETYPE$ --currentattempt=$SERVICEATTEMPT$ --maxattempts=$MAXSERVICEATTEMPTS$ --serviceeventid=$SERVICEEVENTID$ --serviceproblemid=$SERVICEPROBLEMID$ --serviceoutput="$SERVICEOUTPUT$" --longserviceoutput="$LONGSERVICEOUTPUT$" --servicedowntime=$SERVICEDOWNTIME$`
