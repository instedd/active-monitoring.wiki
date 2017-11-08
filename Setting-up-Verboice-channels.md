Until we fully automate the Verboice configuration in ActiveMonitoring, there are some manual steps you have to take on Verboice to set up the communication channels.

# 1 - Create a Project

[Create a new Project in Verboice](https://github.com/instedd/verboice/wiki/GettingStarted#create-a-project), and set the Status Callback URL with the value specified in the "Choose a Channel" step in the Campaign creation page. Leave both User & Password fields blank.

# 2 - Create a Call Flow

Inside the Project, go to the "Call Flows" tab and select "Add Call Flow". Change its Mode from "Design your app in Verboice" to "Use an external application", and fill the URL with the "Call Flow Callback URL" you see in the Campaign creation form. Once again, leave the User & Password fields empty.

# 3 - Set up a Channel

Set up your communication channel in Verboice. The specific configurations may vary between different providers, so [read the official related Verboice documentation](https://github.com/instedd/verboice/wiki/GettingStarted#create-a-channel). Choose the Call Flow created in the previous step as the channel's "Call Flow for incoming calls".

# 4 - Select the channel in ActiveMonitoring

Refresh the Campaign creation page, and scroll down to the "Choose a Channel" step. You should see your channel listed there, or some instructions to authorize Verboice's channels to be shown in the app. Follow the instructions, if any, and select the channel whenever you see it - then you're all set up!