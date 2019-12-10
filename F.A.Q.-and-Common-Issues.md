## Q: Can I run this workshop in AWS Cloud9?
A: Yes, but you will need to use the Cloud9 preview and setup amplify to use the Cloud9 credentials file (info TBD)
## Q: I'm seeing an error when I run `amplify push` "Multiple IAM policies have the same policy name..." or "The following resources failed to push [LambdaExecutionRole, AdminGroupRole].
A: Make sure you're running the current Node LTS version and not on an old version of node or amplify-cli. You may need to run `amplify delete` to remove the project state and re-initialize the project with `amplify init`
## Q: When I run `npm start` my application doesn't appear, instead I get an error.
A: Make sure you've run `npm install`, properly formatted your code, put any copy/paste in the right location(s) and closely followed the lab guide. Failure to do these things will result in a failing build for your app
## Q: I'm seeing an Permission Denied error with installation of amplify-cli and/or amplify-category-video.
A: Run npm as root user using 'sudo' 
## Q: I'm seeing an error when I run `amplify init`: failed due to permissions
A: Check that the credentials in .aws/credentials file is properly formatted and Check to make sure IAM role has admin permissions.
## Q: On windows `amplify init` fails because "Running scripts is disabled on this system"
A: Run `Set-ExecutionPolicy RemoteSigned` and agree to the prompt that appears to give amplify-cli the permissions it needs to execute

