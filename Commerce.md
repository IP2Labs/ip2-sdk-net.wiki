To execute a commerce transaction , do the following 
####Create gateway 
    gateway = new IP2Gateway
            {
                Enviroment = IP2.Gateway.Enum.Enviroment.SANDBOX,
                SubscriptionId = "YOUR_SUBSCRIPTION_ID",
                AccountId = "YOUR_ACCOUNT_ID",
                Username = "YOUR_USER_NAME",
                Password = "YOUR_PASSWORD",
            };
####Get list of products you can sell 
    var products = gateway.GetProducts();
####Get Product Items 
    var productItems = gateway.GetProductItems(new Uri(PASS_IN_PRODUCT_URI)
####Add commerce parameters 
    //Commerce  Params 
                        var productParams = new Dictionary<string, object>();
            productParams.Add("Name", "Airtime");
            productParams.Add("PhoneNumber", "256776120056");
            productParams.Add("Amount", "1000");            //Payment  Params 
            var channelParams = new Dictionary<string, object>();
            channelParams.Add("Channel", "SMS");
            channelParams.Add("PhoneNumber", "256776120056");
            channelParams.Add("Message", "You have sent 2000 to bro");
            //MetaData Params 
            var metadataParams = new Dictionary<string, object>();
            metadataParams.Add("Location", "00");

####Create the commerce request 
        var request = new CommerceRequest
            {
                RequestId = Guid.NewGuid().ToString(),
                BatchId = Guid.NewGuid().ToString(),
                Amount = 1000,
                Product = "AIRTIME",
                Channel = "SMS",
                Memo = "Memo about the service",
                ChannelReference = channelParams,
                ProductReference = productParams
            };

####Execute the request 

    var response = gateway.Purchase(request);

            //check the response 

            if (response.ResponseCode == 100)
            {
                //OK 
            }
            else
            {
                //NOT OK  
            }

###Instant Payment notification 
The commerce process on IP2 is asynchronous and in instances where user approval is required may take minutes to complete. 
We call you back after a payment has been completed 

    ///Sample code for IPN