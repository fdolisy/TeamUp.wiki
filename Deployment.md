# Getting in
1. Ensure you are connected to the UTD VPN
2. SSH using the provided name and password from the professor
3. You are now on the server
4. To access the code base, `cd TeamUp`

Currently, the server and frontend are running on this server, any code changes on either will require a new deployment

1. Pull all code changes using `git pull`

## Dealing with Frontend Code Changes
1. `cd client`
2. pull down your change - `git pull`
2. `npm install` -installs any potential new dependencies
3. FINISH

## Dealing with Server Code Changes
1. `cd server`
2. run `pm2 stop TeamUp` - to stop the server from running
2. pull down your change - `git pull`
2. `npm install` -installs any potential new dependencies
2. to test your change without keeping it running - `npm run app` (recommended to test before deploying)
6. to deploy your change - `pm2 start app.js --name TeamUp`
7. To ensure the background process is running, run `pm2 status` and you should see `TeamUp` in green, otherwise its not running
