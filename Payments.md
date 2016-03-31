Payments have the following functionality

1.	Request payment which enables a business to request and accept payment from its customers 
2.	Deposit payments which enables a business to deposit money onto a customer’s account. 

To execute a payment transaction , do the following 
####Create gateway 
    gateway = new IP2Gateway
            {
                Enviroment = IP2.Gateway.Enum.Enviroment.SANDBOX,
                SubscriptionId = "YOUR_SUBSCRIPTION_ID",
                AccountId = "YOUR_ACCOUNT_ID",
                Username = "YOUR_USER_NAME",
                Password = "YOUR_PASSWORD",
            };
####Add payment parameters 
    //Payment  Params 
            var paymentParams = new Dictionary<string, object>();
            paymentParams.Add("AccountId", "256776120056");
            paymentParams.Add("Message", "MESSAGE_THAT_WILL_BE_DISPLAYED_TO_USER_POST_PAYMENT_REQUEST");
            //Product Params 
            var clientParams = new Dictionary<string, object>();
            clientParams.Add("YOURID1", "ID FROM YOUR SYSTEM");
            clientParams.Add("YOURID2", "ID FROM YOUR SYSTEM");
            clientParams.Add("YOURIDN", "ADD AS MANY ID'S");
            //Channel Reference Params 
            var channelParams = new Dictionary<string, object>();
            channelParams.Add("Channel", "SMS/EMAIL/APP");
            channelParams.Add("Account", "PHONE/EMAIL/APPID");
            channelParams.Add("MESSAGE", "MESSAGE TO DELIVER AFTER SUCCESSFULL TRANSACTION");


####Create the payment request 
    var request = new PaymentRequest
            {
                RequestId = Guid.NewGuid().ToString(),
                BatchId = Guid.NewGuid().ToString(),
                Amount = 1000,
                Channel = "SMS",
                Payment = "MTNUGMOMO",
                Memo = "Memo about the service",
                ChannelReference = channelParams,
                PaymentReference = paymentParams,
                ClientReference = clientParams
            };
####Execute the request 
Use request payment function to ask a user to pay you 
    var response = gateway.RequestPayment(request);

            //check the response 

            if (response.ResponseCode == 100)
            {
                //OK 
            }
            else
            {
                //NOT OK  
}

Use deposit function to add money to your users account  
    var response = gateway.Deposit(request); 

            //check the response 

            if (response.ResponseCode ==100)
            {
                //OK 
            }
            else
            {
                //NOT OK  
            }
###Instant Payment notification 
The payment process on IP2 is asynchronous and in instances where user approval is required may take minutes to complete. 
We call you back after a payment has been completed 

    ///Sample code for IPN  