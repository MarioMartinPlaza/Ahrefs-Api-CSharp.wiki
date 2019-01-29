```
 AhrefsAuthentication ahrefsAuth = new AhrefsAuthentication("29a69e88.....");
 AhrefsWrapper ahrefsWrapper = new AhrefsWrapper(ahrefsAuth, AhrefsEndpoints.ApiV2);

 AhrefsQuery ahrefQuery = new AhrefsQuery
 {
   From = AhrefsFrom.backlinks,
   Limit = 100,
   Target = "blog.ahrefs.com"
 };

 var resultAhrefs = ahrefsWrapper.MakeRequest(ahrefQuery);
```