# About LTI
This app can be used as a `tool provider` with a `tool consumer` such as a LMS ([moodle](https://moodle.com/), blackboard...).

See this [ressource](https://www.edu-apps.org/code.html) for any information about LTI.

![schema](https://www.edu-apps.org/coding/tool_launch.png)

# LTI implementation

LTI implementation is based on [IMSGlobal/LTI-Tool-Provider-Library-PHP](https://github.com/IMSGlobal/LTI-Tool-Provider-Library-PHP).

More than word, the best thing is to look at coding elements:
* service: todo
* controller: todo


# Register a new consumer tool

## E-media side 

This action can be achieved using the following command `php bin/console app:lti-register-consumer`, eg: 

`php bin/console app:lti-register-consumer --consumerKey=moodle-prod.local  --consumerName=moodle --consumerSecret=ThisIsASecret`

## Learning Tool Consumer side

Here is an exemple with the `external t'ool activity` in MOODLE LMS:

todo screenshot

## Testing
todo
