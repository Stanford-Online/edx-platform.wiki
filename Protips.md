## Local Code Development

#### [[Python Virtualenv Post-Activation Hooks]]
How to set up python virtualenv post-activation hooks to automatically change directories and set up variables when when activation virtual environments.
***

## Database Tasks

#### [[Restarting Repairing Mongo]]
How to repair Restart Mongo, when it doesn't do so automatically in devstack.
***

#### [[Connect SequelPro to Devstack]]
Entering settings and addressing potential hiccups when connecting SequelPro to Devstack for the first time.
***

## Team Chat

#### [[Connect to HipChat and Slack from a single client]]
How to set up and use a single chat client for multiple chat services.
***

## Debugging tests

#### Drop into pdb shell upon exception in nosetests

From edx-platform, open pavelib/utils/test/suites/nose_suite.py and add `opts += ' --pdb'` to the end of test_options_flags (member of the NoseTestSuite class).  Now, you can run paver test_system as before and if an uncaught error is raised, you will be dumped to a pdb shell instead of failing the test and continuing.
***

## Managing Merges
- [[Merge smoothly from upstream|protip merge smoothly]]
