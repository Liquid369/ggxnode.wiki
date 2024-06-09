# Introduction
Staking and setting up a validator on GGX Network is not a complex task but requires some careful setup to give yourself a secure configuration for your GGX tokens.

## Prerequisites
Before you start, make sure you have the following:

- Access to the GGX Explorer.
- Polkadotjs Chrome Extension.
- Basic understanding of how to use the GGX Explorer.

### 1. Navigate to GGX Explorer and Connect Wallet
The GGX explorer can be found [here](http://explorer.ggxchain.io/), and the explorer should be recognizing your Polkadotjs Chrome Extension for you, showing your address in "Accounts".

If not, please create 2 addresses by opening the Polkadotjs Chrome Extension, and selecting the '+' symbol to create a new account for each. Save your seed phrases, these are the most important ways to recover your accounts, tokens, and validator.

<img width="332" alt="validator-create-acct" src="https://github.com/Liquid369/ggxnode/assets/45834289/000cd2eb-0490-434d-ae14-625ace5924f1">

Name the first one "Whatever Stash" and the second one "Whatever Proxy"

### 2. Funding Validator and Proxy
Now that we have the addresses needed, you have either already got ~1100 GGX or need to request this amount so we can proceed. If you have the funds we will transfer them to the address we have created and labeled as "Whatever Stash" for ease, we will refer to it as this moving forward.

We will send most funds 1090 to the "Whatever Stash" and the remaining 10 GGX to the "Whatever Proxy", because this is a way to control specific features for our Validator, we want to keep some tiny funds for TX Approvals.

### 3. Creating Proxy
We will need to go to the the "Developer" tab and choose "Extrinsics"
<img width="913" alt="Screenshot 2024-06-03 at 2 29 08 PM" src="https://github.com/Liquid369/ggxnode/assets/45834289/d8c603cd-ccae-45bb-83ed-52dd2a3cdeb0">

We now need to change the "system" extrinsic to "proxy", your page should look like below after entering the "Extrinsics" page.
<img width="1195" alt="Screenshot 2024-06-03 at 2 30 19 PM" src="https://github.com/Liquid369/ggxnode/assets/45834289/6a71bd40-ea4b-4774-832d-56b21c96aede">

After changing to "proxy" the page should look like so, and the option addProxy should be automatically selected first. For the Proxy we would want to set the "Any" to "Staking" so it only has these permissions from your stash account.

<img width="1445" alt="Screenshot 2024-06-09 at 6 58 34 AM" src="https://github.com/Liquid369/ggxnode/assets/45834289/85763ef9-944c-4b19-964e-22b0d744cd64">

The top address chosen should be your "Whatever Stash" as we set earlier, while the "Id AccountId" should be your "Whatever Proxy". Once that is confirmed all good, we now select "Sign and Submit. This creates our proxy address by submitting it on chain.

### 4. Cleaning up Wallet Accounts
Since the new launch and setup we are using Proxy Accounts, which give the Stash account the potential to be an offline or cold wallet. So we want to now go to our Polkadotjs Chrome Extension and copy the "Whatever Stash" address. Then click on the "..." to "Forget Account".
Even if you plan to not use it as a cold wallet, for the setup and understanding of how this new process works, follow this for now and you can re-import by your seed phrase that you saved at the start of this guide.
<img width="261" alt="Screenshot 2024-06-03 at 2 35 23 PM" src="https://github.com/Liquid369/ggxnode/assets/45834289/78fd7d8e-da08-467e-afc8-8f3bc1df06b3">

### 5. Adding Proxy Account for Validator
<img width="379" alt="Screenshot 2024-06-03 at 2 37 26 PM" src="https://github.com/Liquid369/ggxnode/assets/45834289/fe90d8da-2042-4986-a126-c2b2c6b6dc41">

On the main "Accounts" page of the explorer is a + button with "Proxied" next to it, this is how we will add our proxy to the explorer so we can finish our Validator setup.

<img width="1099" alt="validator-add-proxied-acct" src="https://github.com/Liquid369/ggxnode/assets/45834289/9d0f383a-483f-40f4-a2cd-da6814a3c822">

Here is where you will copy your "Whatever Stash" address we had copied before forgetting the account. Name it as you named it before.

Then you will be able to see on the accounts page the new proxy after reloading the page.

<img width="1177" alt="validator-manage-proxy" src="https://github.com/Liquid369/ggxnode/assets/45834289/fa4215ea-3292-46f4-9b70-94b2201777ca">

If you hover over the blue icon, it tells you how you can manage the Proxy, revoking its access or adding another maybe.
<img width="1097" alt="Screenshot 2024-06-03 at 2 41 55 PM" src="https://github.com/Liquid369/ggxnode/assets/45834289/c2c73a90-08c7-43ab-ba2d-a3d15e8a6148">

### 6. Bonding to Proxy and Validating
Now from here we want to navigate to the Networks "Staking" page so that we can select "Accounts". On this page we will be creating a "Stash" to then "Validate" with after. 

When you click the "+ Proxied" button you should see a screen like the following:
<img width="1092" alt="Screenshot 2024-06-03 at 2 45 32 PM" src="https://github.com/Liquid369/ggxnode/assets/45834289/cbd735c5-7ca4-4dd0-bb38-679e4edf218b">

We will bond and then we need to sign and submit as below:
<img width="1108" alt="validator-proxy-bond" src="https://github.com/Liquid369/ggxnode/assets/45834289/41aff9b5-8f5b-4071-957a-1c557db95e84">

Once it is bonded, you should see the stash on the account screen with the "Session Key" next to your stash. 
<img width="1169" alt="validator-after-bond-session-key" src="https://github.com/Liquid369/ggxnode/assets/45834289/dd7d3808-218d-4a3a-8bc3-91684b8044c7">

Note: Session key was accessed in following the doc (here)[https://docs.ggxchain.io/sydney-testnet/validator-guides/how-to-setup-a-validator-node.html] we need this key to be entered in on the next screen so we can then choose to start our Validator.
<img width="1108" alt="validator-session-key" src="https://github.com/Liquid369/ggxnode/assets/45834289/40b81193-cc9b-4e9f-b00b-b0abf812bd9c">

We need to select "Set Session Key" and then authorize the following transaction. 
<img width="1094" alt="validator-auth-session-key" src="https://github.com/Liquid369/ggxnode/assets/45834289/139948a4-9cd5-4a2c-96d1-9ff7077d7abb">

The "Session Key" button should now be replaced with a "Validate" button.
<img width="1172" alt="validator-set-validate" src="https://github.com/Liquid369/ggxnode/assets/45834289/a7d60730-7ab7-4149-9333-6bc02dd94e68">

We select the validate button and then have to set our commission rate.

<img width="1103" alt="validator-set-commission" src="https://github.com/Liquid369/ggxnode/assets/45834289/980dd0cb-8824-4889-b643-bb2f605bad56">

Lastly, lets now authorize the transaction.
<img width="1102" alt="validator-auth-validate" src="https://github.com/Liquid369/ggxnode/assets/45834289/fdb4216d-5ec2-4f2d-af36-f0091e43a81c">

If all is successful you should see the following now
<img width="1183" alt="validator-successful-setup" src="https://github.com/Liquid369/ggxnode/assets/45834289/7249e541-4be1-437d-9d2d-9b664084d3a8">


