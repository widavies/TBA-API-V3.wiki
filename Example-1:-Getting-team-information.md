    ```java// Set TBA auth token
    TBA.setAuthToken("my auth token")
    // Create TBA object
    TBA tba = new TBA();
    // Pull the team object (make sure to do this asynchronously if it updates an UI 
    Team team = tba.getTeam(4859);
    // Each model has a handy .toString method
    System.out.println(team);```