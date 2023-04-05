# Test Plan

## Unit Tests

Unit tests for this system will test the classes involved in the retrieval and processing of data from the MVNU website. The running of the tests will be executed when the file is executed directly. This will likely involve parsing a view statically stored files. The inputs for this will be the files, and the expected outputs will be all of the links to other pages, and to resources that it finds. These lists will be compared to a predetermied list of exptected results. The appropriate terminal output will be shown to indicate the result of this test.


## Component Tests

One test will be to insure that proper parameter values will be passed to the run function of the archive tool from the user form input. This test will involve putting checks for valid data at the beginning of the run function, and attempting to fill in the form with all sorts of what could be problematic data. 

Another thing that will be tested is that the timing of the get requests to the MVNU website is working properly. This tool retrieves the data in an asynchronous way, so I will incorporate checks to ensure that duplicate pages are not being requested, and to ensure that pages are being retrieved successfully. 

## System Tests

System testing will involve that attempting to add and delete users, add and delete archives, all in various circumstances. This must prove to be succesful. System testing will also involve ensuring that users cannot perform any actions that they aren't authorized to.

## User or Customer Tests

I will instruct several people to attempt to perform a specific set of tasks, and observe if any issues arrise during this. I will also investigate the state of the program after everything is complete to make sure that it is as expected.

## Performance Tests
This will involve unexpted network interuptions, power losses, many simultaneous connections, and many simultaneous requests for archive creation.
