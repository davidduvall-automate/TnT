# TnT
Track and Trace application test automation using Python

# Gtz.Quality.Tnt.ApiAutomation 

 Python project for Track and Trace API acceptance testing. 

 

## Tech stack used

1.  Python 3+ as programming language

2.  Pytest as unit test framework

3.  Requests as library for api tests

4.  Pycharm IDE

 

## Setup and Installation

```

$ git clone https://globaltranz.visualstudio.com/...

$ cd Gtz.Quality.Tnt.ApiAutomation

$ virtualenv -p python3 venv   # Create virtual environment

$ source venv/bin/activate # Activate virtual environment

$ pip install -r requirements.txt

```

 

## Project structure

![Project Structure](projectstructure.JPG)

 

-   /test_data/ :  Contains json's packages that create objects setting test data in order to cover the test scenarios.

-   /tests/ :  Contains test scripts packages for different track and trace features.

-   /tests/base_test.py : Class to be inherited that contains the basic test parameter settings.

-   /utilities/ :  Common settings.

-   /utilities/commons.py :  Common methods to be used in the different tests.

-   /utilities/custom_logger.py :  File with method for writing log.

-   /utilities/read_json_file.py :  Class with methods for reading json files and environment urls.

-   /utilities/test_status.py :  Class with methods that allow to mark tests as successful of failed.

-   /utilities/util.py :  Class with methods that allow to check responses.

-   /config.cfg :  Definition fo environment urls and token.

-   /definitions.py :  Definition of constants, paths to json's files, lists with tests values, etc.

-   /pytest.ini :  Markers definition.

-   /requirements.txt :  List of libraries required for project execution.

 

## Writing tests

Our test file consist of four parts:

 

### Imports:

```

import pytest

 

#Importing jsons files paths and message constants

from definitions import SINGLE_LOAD_JSON, STATUS_CODE_200, MODEL_VERIFIED_MSG

 

#Inherited from the test base class

from tests.base_test import BaseTest

 

#Common methods import

from utilities.commons import create_new_load, remove_loads, post_manual_track_load_location, get_load_details

```

 

### Base class inheritance:

```

class LoadBoardTests(BaseTest):

    def __init__(self, base_url):

        BaseTest.__init__(self, base_url)

 

app_setup = LoadBoardTests('loadboard')

```

 

### Before and After module:

```

@pytest.fixture(scope="module", autouse=True)

def create_and_remove_data():

 

    #Creating loads by postLoads at the beginning of module

    create_new_load(SINGLE_LOAD_JSON)

    

    yield

    

    #Removing loads by postLoads at the beginning of module

    remove_loads(SINGLE_LOAD_JSON)

```

 

### Test script:

```

@pytest.mark.qa

def test_PostLoadStatus_invalid_loadId():

    """Trying to set a new status with an invalid loadId"""

    

    #Defining api uri

    api_uri = "/Load/PostLoadStatus"

    

    #Json file with object test data

    input_file = app_setup.file.get_json_file('test_data\\track_and_trace\\post_load_status'

                                              '\\post_load_status_invalid_loadid.json')

 

    #Performing a postLoadStatus

    response = asyncio.run(post_load_status(input_file))

    

    #Verifying status code (Status Code == 500)

    is_status_ok = app_setup.util.verifyTextMatch(str(response.status_code), str(500))

    app_setup.test_status.mark(is_status_ok, STATUS_CODE_500)

 

    #Get response content

    data = app_setup.util.get_data_from_json(response.content)

    

    

    #Verifying response

    same_message = app_setup.util.verifyTextContains(str(data.Message), "Failed to update last human track date on load.")

    app_setup.test_status.markFinal("test_PostLoadStatus_invalid_loadId", same_message,

                                    f"Failed to retrieve load with id {input_file['loadId']}")

```




## To Run the tests:

Run a particular test:
```

>pytest tests/track_and_trace/test_track_and_trace_automatic_load_status_updates.py
```

 

Run all tests:
```

>pytest -s
```

