# Adding delet to severs

If you somehow haven't realised already, the first step to getting delet set up is to actually add it to your server(s). Doing this is actually very simple,
as you will see in the following steps.

### Step 0
Before you begin, please be aware that you can only add delet, or any bots to a server if you have a role with the **Manage Server** permission. If you're the server owner, you'll have this permission by default, regardless of what permissions your role has, as you have all permissions.

### Step 1
Head to delet's website, [delet.js.org](https://delet.js.org).

### Step 2
Click the appropriately labelled "**Add to Discord**" button. You can't possibly miss it!

![add to Discord](https://vgy.me/zB9sVd.png)

You should then be taken to a website controlled by Discord. The URL should look exactly like this:

![oauth2](https://vgy.me/81W2sG.png)

It is important that this is the URL, because:
- the `client_id=314444116677099541` part of the URL tells Discord that the bot we're adding is delet, as `314444116677099541` is delet's client ID. Having a different number here will either cause an error, or take you to a different bot's authorisation page
- the `permissions=305528022` part of the URL tells Discord what permissions to give delet when it joins your server. `305528022` is the calculated number for all of delet's required permissions. Some features may not work if delet does not have all required permissions.

### Step 3
Select which server you'd like to add delet to. All servers you have the "**Manage Server**" permission on will appear here. You will also be able to see all the permissions that delet requires. We **highly recommend** that everything remains checked - only the necessary permissions appear here anyway. If delet has insufficient permissions, some commands and features may not function properly. Once you've chosen your desired server, click the "Authorize" button:

![authorize button](https://vgy.me/aonXhM.png)

You may then be required to complete a reCAPTCHA to prove that you're not a robot.

### And you're done!
If you've successfully completed these steps, you'll see that delet would've appeared in the member list of your server.
You should also have received a DM from delet.
delet will have a self-named role, which is what gives it its permissions. You may add any other roles you wish!
