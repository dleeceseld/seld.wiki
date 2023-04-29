## Installation Notes

Requires a Linux server running Logstash 8.5+ 

Hardware sizing depends on performance needs, a virutal machine with 8 cores seemed optimum because it can run the SELD ruby modules and Logstash without much contention.  Logstash benefits from RAM when the pipelines have a lot of post processing.


## Installation Steps

1. Install the SELD repo in /opt,  Logstash pipelines and Ruby modules presume /opt/seld is home.
2. sudo git clone https://github.com/dleeceseld
3. Check a couple file locations to make sure everything downloaded as expected.
4. There should be two main software directories, three log processing directories and a utilities directory that has a few post processing scripts.


With the magic of GIT, that is pretty much it for the installation

![Screen shot of the SELD software installation](images/SELDinstall.png)
