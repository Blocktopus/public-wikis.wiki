![](https://www.dropbox.com/s/2mm5509701819iv/Blocktopus_logo-hot_purple.png?raw=1)

Blocktopus protects your DApp from unverified Ether wallets. 
The most common scenario is to protect a Token Sale from receiving funds from non KYC'd users.
Apart from user verification, Blocktopus also performs periodic Anti-Money Laundering/Counter-Terrorist Financing checks of the verified users and is location-aware, meaning that it will also block attempts from locations that the DApp doesn't want to accept payments from (like i.e. the U.S. or China). The location protection is not a simple IP filtering (which is trivially bypassed by using a proxy). Instead, it is driven by a proof of location document (i.e. utility bill issued to the name of the KYC'd user) that is provided when the user submits his KYC data.

# Smart contract integration

In order to make your Smart Contract able to receive Ether from Blocktopus wallets, you need to integrate Blocktopus' guard Solidity library.
Please follow the instructions in the sample crowd sale [here](https://github.com/Blocktopus/blocktopus-guard).

⚠️ **Don't forget to perform an audit on your Smart Contract since any bug can lead to catastrophic failures such as loss of the contract's funds** ⚠️

The [BlocktopusGuard](https://github.com/Blocktopus/blocktopus-guard) Solidity library was audited by [Dedaub](https://www.dedaub.com/) on the 20th of September 2019.

![](https://www.dropbox.com/s/oe4fxsdrm48u9yg/Screenshot%202019-09-23%20at%2018.37.37.png?raw=1)

Once the Blocktopus Guard library is integrated in your Smart Contract, [contact Blocktopus](mailto:support@blocktopus.io) in order to set up a tenant for your organization which will enable the end-to-end integration between the Blocktopus [web app](https://blocktopus.io/) and your Smart Contract.

# White labeled user flow integration

The Blocktopus web app supports the end-to-end scenario of a user performing his KYC process and then sending funds to a Smart Contract. 
The most common scenario so far though is that the Blocktopus partners want to whitelabel the Blocktopus sign-up process into the UX of their landing page.

In order to embed Blocktopus' sign-up process that will initiate the KYC process in your landing page, you need to embed the embedded version of the Blocktopus sign-up page as an iframe and pass as a parameter your registered organization name. For example:

```
<html>
  <body>
    <script>
      // The following JavaScript resizes the iframe's height when Blocktopus' embedded page's height changes
      window.addEventListener("message", receiveMessage, false);
        
      function receiveMessage(event) {
        if (event.data.event_id == 'blocktopus_height') {
          iframe = document.getElementById("blocktopus_iframe");
          iframe.height = event.data.value + "px";
        }
      }
    </script>

    <iframe id='blocktopus_iframe' src="https://embed.blocktopus.io/token_buyers/sign_up?organization=REGISTERED_ORGANIZATION_NAME" width="100%" height="500px"/>
    
  </body>
</html>
```

⚠️ **In order to register your organization in Blocktopus and get your REGISTERED_ORGANIZATION_NAME, [contact the Blocktopus support](mailto:support@blocktopus.io)** ⚠️

Then this iframe will render the Blocktopus sign-up widget, where the user is able to sign-up to Blocktopus by providing his email and password:

![](https://www.dropbox.com/s/nkfjj5s7rqx2b5o/Screenshot%202019-09-16%20at%2023.47.13.png?raw=1)

💡 _This page's CSS can be modified in order to give a white labeled feeling_ 💡

Once the user signs-up, he receives an email to confirm his email address:

![](https://www.dropbox.com/s/hjim5ix0qq04xy2/Screenshot%202019-09-16%20at%2023.51.33.png?raw=1)

💡 _This email's CSS can be modified in order to give a white labeled feeling_ 💡

Once the user clicks on the confirmation link, his Blocktopus account gets verified and he is automatically signed-in and redirected to his KYC panel:

![](https://www.dropbox.com/s/e7xyv0zdla537lc/Screenshot%202019-09-17%20at%2000.07.56.png?raw=1)

💡 _This page's CSS can be modified in order to give a white labeled feeling_ 💡

Once the user submits all his documents he will receive an email with the outcome of the review.
In case the review was unsuccessful, the email will contain feedback on what needs to be done in order to submit a correct one.

In case the KYC review was successful, the user will receive a link to access his associated Blocktopus Wallet:

![](https://www.dropbox.com/s/09oac5ye2kqic9s/Screenshot%202019-09-18%20at%2004.46.16.png?raw=1)

![](https://www.dropbox.com/s/idyvrhqcl7b0jj9/Screenshot%202019-09-18%20at%2004.53.52.png?raw=1)

💡 _Each time a user gets successfully KYC'd, an Ether wallet is created and attached to his Blocktopus account_ 💡


Now the identified user is able to send Ether to his Blocktopus Wallet, and then send his funds to your Smart Contract.

# Anti-Money Laundering / Counter-Terrorist Financing

In case your business needs the verified users to be checked against AML/CTF sanctions lists, you need to notify the Blocktopus team about the sanctions lists you want your verified users to be checked against.

