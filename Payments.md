Payments have the following functionality 
1.	Request payment which enables a business to request and accept payment from its customers 
2.	Deposit payments which enables a business to deposit money onto a customer’s account. 

To execute a payment transaction , do the following 

    gateway = new IP2Gateway
            {
                Enviroment = IP2.Gateway.Enum.Enviroment.SANDBOX,
                SubscriptionId = "YOUR_SUBSCRIPTION_ID",
                AccountId = "YOUR_ACCOUNT_ID",
                Username = "YOUR_USER_NAME",
                Password = "YOUR_PASSWORD",
            };

