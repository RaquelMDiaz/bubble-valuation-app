# bubble-valuation-app
The valuation app is a Bubble app. This repository merely contains the corresponding documentation.
Website link: https://raquelmarianadiaz-57212.bubbleapps.io/version-test
Backend link: https://bubble.io/page?id=raquelmarianadiaz-57212&version=test&open_chat=true&tab=Design&name=index&ai_generated=true&type=page&wf_item=df0150f7-3865-40e0-b50f-0a50121e7ff3
Access may be granted upon request. To request access, contact Raquel Diaz at raquel.mariana.diaz@gmail.com.

## Tool selection
The application has been built with Bubble.io. Using this tool allows the team to develop an app with an acceptable level of personalization in terms of stylings and backend functionality. Using this tool’s Copilot significantly speeds up the process.
The API was built using mockup.io (see “API” section).

## Architecture
### Frontend
The application has only one page: the `index`. On page load, two components are shown: the valuation request form and the valuation results section. There is a third component, which is hidden by default on page load: the no results section. The valuation results section has no values by default. The valuation request form captures the values that the user inputs: street, street number, postal code, and city. When the user clicks on the submit button, a workflow is triggered in the backend (see “Backend” section). If an address match is found, the corresponding results are shown in the valuation results section. Otherwise, the no results section is dynamically displayed.

### Backend
There are three workflows configured:
1) Page is loaded: this workflow sets a variable on page load that hides the no results section.
2) Button submit-valuation-btn is clicked: this is the application’s main workflow. It is triggered when the user clicks on the submit button on the valuation request form. After the click, the API is called. If a match is found, a record of the input values is created in the database in Bubble. Additionally, the input values are rendered on the valuation results section, including the data retrieved from the API.
3) 404 error: if no match is returned by the API, the no results section is set to visible.

## API
mockapi.io has been used to create one endpoint. The API URL is https://69fe19578c70b15fa3ca3704.mockapi.io/api/v1/valuation. When calling this URL, all the mock data is returned. If correct URL parameters are provided, specific valuations are returned. Otherwise, a 404 error is returned. These are response samples:

### 200 - All resources
`[
    {
        "street": "Amanda Meadows",
        "valuationPrice": "942.09",
        "confidenceInterval": 4,
        "priceSqm": "538.79",
        "streetNumer": "585",
        "postalCode": "59114",
        "city": "Lake Misaelboro",
        "confidenceIntervalHigh": 18,
        "confidenceIntervalLow": 99,
        "id": "1"
    },
    {
        "street": "Danial Harbors",
        "valuationPrice": "811.19",
        "confidenceInterval": 22,
        "priceSqm": "598.90",
        "streetNumer": "39779",
        "postalCode": "61909-4128",
        "city": "North Highlands",
        "confidenceIntervalHigh": 9,
        "confidenceIntervalLow": 25,
        "id": "2"
    },
(…)
]`

### 200 - One resource
`[
    {
        "street": "Amanda Meadows",
        "valuationPrice": "942.09",
        "confidenceInterval": 4,
        "priceSqm": "538.79",
        "streetNumer": "585",
        "postalCode": "59114",
        "city": "Lake Misaelboro",
        "confidenceIntervalHigh": 18,
        "confidenceIntervalLow": 99,
        "id": "1"
    }
]`

### 404 - not found
`"Not found"`

## Database
The database is hosted in Bubble and contains the following data:
1) city: the address city
2) confidence_interval_high: the high end price of the confidence interval
3) confidence_interval_low: the low end price of the confidence interval
4)postal_code: the address postal code
5) price_per_sqm: the price per square meter
6) result_found: boolean to determine whether a match was found
7) searched_at: date and time at which the record was created in the database.

## Trade-offs and future improvements
1) Free service and mock API: a free Bubble subscription and a mock API have been used for building this application. While this is enough for the purposes of this test application, certain Bubble subscriptions offer many more functionalities that could be relevant. In terms of API consumption, the ultimate goal is to retrieve data from a production-like API that contains actual data. This also improves the results shown to the client on the frontend.
2) Error handling: the API should be extended to handle different errors. For ex.: handling incomplete data, requiring authorization, handling bad requests.
3) Expanding database: at the moment, not all the data input by the user in the validation request form is written to the database. Ideally, the data saved should contain the complete address.
4) Data integrity: Furthermore, certain data is not necessary at the moment. For ex.: result_found. This could be removed from the database, since resources are created only if a match is retrieved from the API.
5) Frontend and backend validation: at the moment, basic validation is implemented with the capabilities of Bubble. Both frontend and backend validation should be implemented to make sure that the data entered by the user is correct.
6) API authentication: the current mock API requires no authentication. The goal is to have an API call in place that accepts parameters and returns data. A production application must have a functioning API with authentication to avoid safety issues.
