BurpSuite+SQLMap

 

1. Install BurpSuite and SQLMap onto your test machine.

2. Open BurSuite:

2.1 Options > Misc: check Proxy 'Requests' in Logging.

2.2 Proxy > Options > Proxy Listener: configure proxy.

3. Open browser: configure proxy to the setting setup in step 2.2

4. Send request from the browser, check whether BurpSuite captured the request.

5. Follow step 4 send requests from the test server. 

6. Save the request to the file.(Which is configured in step 2.1)

7. Run the following command to run the test:

sqlmap.py -l sqlmap_Request.txt --batch -smart >sqlmap_Result.txt

8. Analysis the sqlmap_Result.txt file to find xss and sqlmap injection vulnerabilities.

grep "might be injectable" testResult.txt