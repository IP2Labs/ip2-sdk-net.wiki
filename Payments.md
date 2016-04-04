Payments have the following functionality

1.	Request payment which enables a business to request and accept payment from its customers 
2.	Deposit payments which enables a business to deposit money onto a customer’s account. 

To execute a payment transaction , do the following 
####Create gateway 
    IP2Gateway gateway = new IP2Gateway(Environment.SANDBOX, YOUR_SUBSCRIPTIONID, YOUR_ACCOUNT_ID,YOUR_USERID,YOUR_PASSWORD);
####Add payment parameters 
    //Payment  Params 
              Map<String,Object> paymentReference = new HashMap<>();
              paymentReference.put("PhoneNumber","MM_PHONE_NUMBER");
              paymentReference.put("Message", "Message");
            //Channel Params 
              Map<String,Object> channelReference = new HashMap<String, Object>();
              channelReference.put("PhoneNumber","PHONE";
              channelReference.put("Message","Message");
            
####Create the payment request 
    PaymentRequest request = new PaymentRequest(
                       IP2GatewayUtils.generateUniqueID(), 
                       IP2GatewayUtils.generateUniqueID(),
                       new BigDecimal("500"), 
                       "CHANNEL_TO_USE", 
                       "PAYMENT_METHOD_TO_USE", 
                       "MEMO_OF_TRANSACTION",
                       channelReference,
                       paymentReference,
                       null,
                       null);
####Execute the request 
Use request payment function to ask a user to pay you 

    IP2Response response =  gateway.requestPayment(request);
            if (response.ResponseCode == 0)
            {
                //OK 
            }
            else
            {
                //NOT OK  
            }

Use deposit function to add money to your users account  

          IP2Response response =  gateway.deposit(request);;
            if (response.ResponseCode == 100)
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