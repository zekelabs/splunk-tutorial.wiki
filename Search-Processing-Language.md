1. GUI based searches
2. Query based searches

### Basic Splunk Search Commands
1. Simple Search

2. Use of AND

3. Use of OR

4. Use of NOT

5. Use of Top

6. Wildcards

7. dedup

8. head

9. tail

10. stats

11. eval

12. chart & timechart 

13. sort & transaction

### On Homework dataset
* source="homeworkdataset.csv" domain =* type=fail* OR lock* | table _time domain type usr
* source="homeworkdataset.csv" domain =* type=fail* OR lock* |  eval time=strftime( _time, "%H:%M" ) | table time domain

### Search Modes
* Fast Mode
* Smart Mode
* Verbose Mode
