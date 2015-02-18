Welcome to the connecdim-java-webapi-wrapper. With this wrapper, you will be able to monitor lighting controlled by the DALI protocol remotely on the cloud.

The repository includes a full JUnit test suite that has working examples of all the API calls. There is a working example user account that you can use even if you do not yet have an account yet setup.

To use the API in your application associate the connecdimWebAPI.jar file with your java program.


## Setup
The first thing you will need is a Tridonic connecDIM gateway. The Tridonic connecDIM gateway connects DALI Lines and will log data to the cloud. From here you can remotely monitor lighting energy use, lamp failure, emergency lighting and even diagnose problems with your control system.

## Connect to the Cloud
Once you have your connecDIM gateway and user account setup at http://www.connecdim.com/register, you can authenticate your account to the cloud with connecDIM java class.

    MyAccount = new connecdim("john@myaccount.com", "blahlblah");


## Retrieve your Sites and Data
From here you can retrieve multiple sites that you are monitoring in list form, any installed connecDIM hardware on site will then be visible.

    List<connecdimSite> MySites = MyAccount.getSites();
    System.out.println(MySites.get(0).getName());
    System.out.println(MySites.get(0).getStreet());
    System.out.println(MySites.get(0).getCity());

    connecdimGateway MyGateway = MySites.get(0).getGateways().get(0);
    System.out.println(MyGateway.getMac());
    

## Retrieve Data via Hardware Id
Each connecDIM gateway has a unique mac address, once you know the mac address you can pull information about the gateway, and then filter down to the DALI lights from there;
    
    connecdimGateway MyGW = MyAccount.getGateway("00134801DD18");
    System.out.println(MyGw.getName());
    System.out.println(MyGw.getTimeZone());
    System.out.println(MyGw.getInternalIP());
    System.out.println(MyGw.getLastUpdated());
    

Alternatively you can also specify one of the four DALI line numbers and from there pick information about a DALI address;

    connecdimLine MyDaliLine1 = MyAccount.getLines().get(0);
    connecdimAddress MyAddress50 = MyDaliLine1.getAddress(50);
    System.out.println(MyAddress50.getDimLevel());
    System.out.println(MyAddress50.isLampFailed());
    System.out.println(MyAddress50.isPowerRecovered());


If the device is an emergency light fitting you can pull emergency data;

    System.out.println(MyAddress50.getEmergencyStatus());
    System.out.println(MyAddress50.getChargePercent());
    System.out.println(MyAddress50.getDurationTestResult());


And you can also get cloud tracked data for energy consumption and historically tracked information;

    System.out.println(MyAddress50.getName());
    System.out.println(MyAddress50.getStrikeCount());
    System.out.println(MyAddress50.getPowerConsumption());


### Retrieve Fault Information
Or you can monitor faults on your sites at once, retrieving results on which buildings you're maintaining need attention.

    List<connecdimAddress> MyFaults = MyAccount.getFailedDevices();


### Retrieve Historical Device Information
To perform energy calculations or review device history, you can pull data from the cloud. For example, if we wanted the last five historical logs for device 40 we could use the following command to see the last five dim level entries and the date of when they changed.

     List<connecdimAddress> MyHistory = MyDaliLine1.getAddressHistory(40, 5));
     System.out.println(MyHistory.get(0).getDimLevel() + " at " + MyHistory.get(0).getLocalTime());
     System.out.println(MyHistory.get(1).getDimLevel() + " at " + MyHistory.get(1).getLocalTime());
     System.out.println(MyHistory.get(2).getDimLevel() + " at " + MyHistory.get(2).getLocalTime());
     System.out.println(MyHistory.get(3).getDimLevel() + " at " + MyHistory.get(3).getLocalTime());
     System.out.println(MyHistory.get(4).getDimLevel() + " at " + MyHistory.get(4).getLocalTime());


### Retrieve Energy Use
Historical data has a timestamp and power consumption value in Watts. With this information, it is possible to calculate historical information for any device, over any period.

     List<connecdimAddress> MyHistory = MyDaliLine1.getAddressHistory(40, 5));
     System.out.println(MyHistory.get(0).getPowerConsumption() + " at " + MyHistory.get(0).getLocalTime());
     System.out.println(MyHistory.get(1). getPowerConsumption() + " at " + MyHistory.get(1).getLocalTime());
     System.out.println(MyHistory.get(2). getPowerConsumption() + " at " + MyHistory.get(2).getLocalTime());
     System.out.println(MyHistory.get(3). getPowerConsumption() + " at " + MyHistory.get(3).getLocalTime());
     System.out.println(MyHistory.get(4). getPowerConsumption() + " at " + MyHistory.get(4).getLocalTime());
