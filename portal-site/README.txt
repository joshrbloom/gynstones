GynStones portal on gynstones.com/portal: 3 steps

1) Apps Script
   - Open the portal's Apps Script project. Replace Code.gs with the new Code.gs.
   - Deploy > Manage deployments > pencil icon > Version: New version > Deploy.
   - Check the deployment says: Execute as: Me, Who has access: Anyone.
   - Copy the Web app URL (ends in /exec).

2) The page
   - Open portal/index.html in any text editor. Near the top of the script, find
       var API_URL = 'PASTE_APPS_SCRIPT_EXEC_URL_HERE';
     and put your /exec URL between the quotes. Save.

3) Your website
   - Copy the whole portal folder into the root of your GitHub site repo, so it becomes gynstones.com/portal
   - Commit and push. GitHub Pages publishes it. If Cloudflare shows an old copy: Caching > Purge Everything.
   - If the page looks broken, in Cloudflare turn off Rocket Loader and Auto Minify for JavaScript.

Test on a real phone: sign in, fully close the app, wait an hour, reopen. You should still be signed in.
The old Apps Script link keeps working the whole time, so nothing is lost if you want to go back.
