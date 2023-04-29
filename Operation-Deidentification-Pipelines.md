## Rest API Start up

The SELD deidentification pipeline implements format preserving encryption (FPE) via a REST API. Since many fields may require FPE 8 python flask files have been included in the repo. All methods are implemented in all versions of the Flask files, the only difference is the name of the file and the port it is configured to listen on. Run the Flask web services on the same server running the deidentification pipeline because the Ruby modules are configured to call 127.0.0.1:port to reduce network travel time and avoid exposing the encryption API. 

The Flask app currently writes to standard out, not a file so it is recommended to start each service in a separate screen instance instead of background, this allows some debugging if required.

## Log File management

Three directories are installed by default, rawlogs, debuglogs and deidentlogs.  Copy the original logfiles to be deidentified into the /opt/seld/rawlogs directory. Output will be /opt/seld/deidentlogs and you can review any records that may not have been completely deidentified in /opt/seld/debuglogs.

## Key management

Remove the sample keyfile from /opt/seld/api/secrets. Use the FPE key generation file (/opt/seld/api/bin/fpekeys.py) to create a new key file and ensure it is in /opt/seld/api/secrets since this is where the Flask scripts expect to find the key.  Similarly, update the sample sitekeyset.yml to use new values based on the comments in the file.

## Operate Logstash deidentification pipeline

With an Ubuntu 20 package install, path to Logstash is /usr/share/logstash/bin/logstash. Adjust the path according to OS and installation choices.  Include -f /opt/seld/conf/lscfg/[deident config]  and use the complete path, relative paths don't always work.  EG. :

sudo /usr/share/logstash/bin/logstash -f /opt/seld/conf/lscfg/ls_WindowsEVT-JSON-v1-2.conf


