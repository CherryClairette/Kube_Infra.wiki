# Account Setting Up

A super documentation called `KubeQuest - User Guide` can be found on my.epitech.eu in the Kube project. All you need to do is just to follow the **step 1 to step 2** to get your account, and [install aws cli](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) on your laptop for the `sso configuration` part, which later will be used to authentification your login session. So do it please!

# Daily Connection to EC2 Instances

## 1. Through web UI

1.1 Open this link: https://d-806767d0f5.awsapps.com/start/ in your browser of choice.

1.2 Then you should be able to our team account, click on it

1.3 You should be brought to the AWS Console, search for `EC2` in the upper left search bar

1.4 Then follow the step 4 to step 5 in the `KubeQuest - User Guide` to connect yourself to the instance(s).

## 2. In your terminal

2.0 Install AWS SSO plugin

Follow [SSO Session manager extension installation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) and install the plugin which corresponding to your operating system.

2.1 Establish an SSO session

`aws sso login --profile my-profile`

> the `my-profile` should be set up following [this guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html#sso-configure-profile-token-auto-sso) during your account setting up phrase.

2.2 Connect to a specific instance

`aws --profile my-profile ssm start-session --target instanceID` 

2.3 To log out

`aws sso logout`

# FAQs

1. Why I can't see any instances?

For our team, make sure that you're choosing the region as `europe(London) eu-west-2`.

2. Why I failed to start instances?

Well this happens.... Just try later (at night 🤫).

# Useful commands
- if you forgot what was the profile that you set up, run `aws configure list-profiles`