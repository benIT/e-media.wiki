# About LTI
This app can be used as a `tool provider` with a `tool consumer` such as a LMS ([moodle](https://moodle.com/), blackboard...).

See this [ressource](https://www.edu-apps.org/code.html) for any information about LTI.

![schema](https://www.edu-apps.org/coding/tool_launch.png)

# LTI implementation

LTI implementation is based on [IMSGlobal/LTI-Tool-Provider-Library-PHP](https://github.com/IMSGlobal/LTI-Tool-Provider-Library-PHP).

More than word, the best thing is to look at coding elements:
* [service](https://github.com/benIT/e-media/blob/master/src/AppBundle/Services/LtiToolProvider.php)
* [controller](https://github.com/benIT/e-media/blob/master/src/AppBundle/Controller/LtiController.php)


# Register a new consumer tool

## E-media side 

This action can be achieved using the following command `php bin/console app:lti-register-consumer`, eg: 

`php bin/console app:lti-register-consumer --consumerKey=moodle-prod.local  --consumerName=moodle --consumerSecret=ThisIsASecret`

## Learning Tool Consumer side

Here is an exemple with the `external tool activity` in MOODLE LMS:

![ss](https://raw.githubusercontent.com/benIT/e-media/master/doc/screenshots/lti/externalToolMoodleConf.png)

## Testing

Launch link from LMS, you should see your video and be authenticated. 
