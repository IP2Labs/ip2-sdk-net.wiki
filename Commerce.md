To execute a commerce transaction , do the following 
####Create gateway 
    IP2Gateway gateway = new IP2Gateway(Environment.SANDBOX, subscriptionId, accountId, username, password);
####Add commerce parameters 
    //Commerce  Params 
           Map<String,Object> channelReference = new HashMap<String, Object>();
              channelReference.put("PhoneNumber","256777110054");
              channelReference.put("Message","Airtime for naphlin");
              
              Map<String,Object> productReference = new HashMap<>();
              productReference.put("PhoneNumber","256777110054");
              productReference.put("Name", "AIRTIME");

####Create the commerce request 
        CommerceRequest request = new CommerceRequest(
                       IP2GatewayUtils.generateUniqueID(), 
                       IP2GatewayUtils.generateUniqueID(),
                       new BigDecimal("500"), 
                       "CHANNEL", 
                       "PRODUCT_NAME", 
                       "MEMO",
                       channelReference,
                       productReference,
                       null,
                       null);

####Execute the request 

    IP2Response response =  gateway.purchase(request);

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