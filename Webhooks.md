You can automate the creation of databases per user in the background with webhooks.

## Using webhooks locally

It's recommended you use [ngrok.io](https://ngrok.io) to expose our local server to the internet so Clerk can send webhooks to it.

Install the ngrok CLI, and run the following:

```bash
ngrok http 3000
```

> Make sure to change `3000` to the port your Next.js application is running on.

Inside Clerk, go to **Webhooks > Add Endpoint** and enter the URL provided by ngrok + `/webhooks/clerk`, and select `user.created` as the event:

![Add webhook endpoint](https://github.com/user-attachments/assets/9782658b-e104-401f-9d4b-5c915545562d)

Next click on the webhook you just created and copy the signing secret:

![Copy webhook signing secret](https://github.com/user-attachments/assets/8cc45906-8463-4b50-baf8-2aca29f90465)

Add this signing secret to `.env`:

```bash
CLERK_WEBHOOK_SECRET=
```

Now every time a user signs up, Clerk will ping your `localhost:3000/webhooks/clerk` via your tunnel.

**Note: You will need to update the clerk endpoint each time you restart ngrok. Paid ngrok users can set a persistent URL.**

## Using webhooks in production

You will need to deploy the app to Vercel to obtain the Deployment URL. 

Once you have that, update the webhook URL in Clerk:

![Update clerk endpoint](https://github.com/user-attachments/assets/11f15a75-45f2-4d92-bb69-8ada90f852ca)
