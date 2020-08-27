## Pull Requests Dashboard Transitions

### Legend:
:white_check_mark: - Allowed to be moved manually on the board or by corresponded labels. Pull Request approve will be dismissed.<br><br>
:heavy_check_mark: - Allowed to be moved manually on the board or by corresponded labels. Pull Request approve will not be dismissed.<br><br>
:large_blue_circle: - `Approve` action. Manual move is not allowed (`Pull Request` -> `Files Changed` -> `Review Changes` -> `Approve` )<br><br>
:red_circle: - `Request changes` action. Manual move is not allowed (`Pull Request` -> `Files Changed` -> `Review Changes` -> `Request changes` )

***
<sub>**From / Where**</sub>|<sub>**To do**</sub>|<sub>**In progress**</sub>|<sub>**Waiting related**</sub>|<sub>**On hold**</sub>|<sub>**Changes requested**</sub>|<sub>**Ready for QA**</sub>|<sub>**QA in progress**</sub>|<sub>**Extended testing**</sub>|<sub>**To approve**</sub>|<sub>**Pending approval**</sub>|<sub>**Merge in progress**</sub>
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
<sub>**To do**</sub>| |:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:large_blue_circle:| | |:white_check_mark:| |  
<sub>**In progress**</sub>|:white_check_mark:| |:large_blue_circle:|:white_check_mark:|:red_circle:|:large_blue_circle:| | |:white_check_mark:| |  
<sub>**Waiting related**</sub>|:white_check_mark:|:white_check_mark:| |:white_check_mark:|:red_circle:|:large_blue_circle:| | | | |  
<sub>**On hold**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:| |:red_circle:|:large_blue_circle:| | |:white_check_mark:| | 
<sub>**Changes requested**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:| |:large_blue_circle:| | |:white_check_mark:| |  
<sub>**Ready for QA**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:large_blue_circle:|:heavy_check_mark:|:heavy_check_mark:|:white_check_mark:| |  
<sub>**QA in progress**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:heavy_check_mark: :large_blue_circle:| |:heavy_check_mark:|:white_check_mark:| |:heavy_check_mark: 
<sub>**Extended testing**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:heavy_check_mark: :large_blue_circle:|:heavy_check_mark:| |:white_check_mark:| |:heavy_check_mark: 
<sub>**To approve**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:large_blue_circle:| | | |:white_check_mark:|  
<sub>**Pending approval**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:large_blue_circle:| | | | |  
<sub>**Merge in progress**</sub>|:white_check_mark:|:white_check_mark:|:large_blue_circle:|:white_check_mark:|:red_circle:|:large_blue_circle:| | | | |  

### Additional column requirements
**Waiting related** - all related pull requests must be approved to move from this column.