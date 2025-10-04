# SHOPAIASSIST-app-ml-api
SHOPAIASSIST Intelligent Assistant - Machine Learning API

## Overview
This API is built using FastAPI. It is a RESTful API that provides the following endpoints:
- `/mlapi/product_support`:
    - This endpoint accepts a POST request with a JSON payload containing the following fields:
        - `query`: The query asked by the user to the chatbot.
        - `chat_history`: The chat history of the user with the chatbot. The chat history is a list of dictionaries, where each dictionary contains the following fields:
            - `role`: The role of the speaker. It can be either `user` or `assistant`.
            - `content`: The content of the message.
        - `product_line`: The product line(s).
        - `products`: The list of the products that the user is interested in. Each product is a string. If not None, `product_line` is ignored.
        - `internal`: A boolean value indicating if the user is an internal user or not. If the user is an internal user, then the value is `true`, otherwise it is `false`.
         - `sources`: Source of the content. List containing one or both of ["AEM", "webpage"]. AEM refers to Adobe Experience Manager and Weblink to legacy Help Centers. If not provided, all sources are considered <br>
    - The model for the the request is `QueryModel`, which is given in `src/models.py`.
    An example of the request is given below:
        ```json
        {
            "query": "What's the difference between RecordSet and Topic?",
            "chat_history": [
                {
                    "role": "user",
                    "content": "Hello"
                },
                {
                    "role": "assistant",
                    "content": "Hello! How can I assist you today? Do you have any questions related to SHOPAIASSIST?"
                }
            ],
            "product_line": null, // You can provide the product line(s) here. For example a string like "Platform" or a list of strings like ["Platform", "Indirect-Tax"]
            "products": ["Data Hub",
                        "Events",
                        "Calendar",
                        "API Administration",
                        "Indirect Tax Determination - Enterprise Cloud",
                        "Overall Platform Help",
                        "General Indirect Tax Help"], // If this is None, then the product line(s) will be used.
            "internal": true,
            "sources": ["AEM"]
        }
        ```
    - The response of the endpoint is a streaming response, of type `application/x-ndjson`, which is a JSON Lines format. Each line in the response is a JSON object containing one of the following fields:
        - `message`: This json object will contain the message of the LLM that needs to be displayed to the user.
        - `retrieved_urls`: This json object will contain a list of the URLs retrieved. If the user had asked a general chit-chat question, this will be an empty list. In case the user had asked a question related to a product, this will contain the URLs which are json objects with the following fields:
            - `title`: The title of the URL.
            - `url`: The URL of the page.
        - `open_ticket`: This json object will contain a boolean value. If the value is `true`, then the user needs to be asked if they want to open a ticket. If the value is `false`, then it is not needed to ask the user if they want to open a ticket.
        - `reformulated_query`: Reformulated query in case it has been reformulated, otherwise this is the original query.
    - A streamlit app (`src/test_streamlit_app.py`) is also provided to test the API. In this file, a python function `decode_stream` is provided for decoding the response of the api.
        ```python
        api_url = "https://{SERVER_BASE_URL}/mlapi/product_support"

        def decode_stream(stream, reformulated_query, retrieved_urls, open_ticket):
            for line in stream.iter_lines():
                # filter out keep-alive new lines
                if line:
                    resp_json = json.loads(line.decode('utf-8'))
                    # st.write(resp_json)
                    if "reformulated_query" in resp_json:
                        reformulated_query[0] = resp_json["reformulated_query"]
                    elif "message" in resp_json:
                        yield resp_json["message"]
                    elif "retrieved_urls" in resp_json:
                        retrieved_urls.extend(resp_json["retrieved_urls"])
                    elif "open_ticket" in resp_json:
                        open_ticket[0] = resp_json["open_ticket"]
        
        reformulated_query = [""]
        response = requests.post(api_url, json=req, stream=True) # req is the request json
        retrieved_urls = []
        open_ticket = [False]

        stream = decode_stream(response, retrieved_urls, open_ticket)
        ```

- To run the api clone the repo and checkout to develop branch. Then run:
  ```shell
     poetry install
     source .venv/bin/activate
     uvicorn src.main:create_app --host 127.0.0.1 --reload
  ```

- Once you run the app, you can navigate to `http://127.0.0.1:8000/mlapi/docs` to access the swagger.

- Access to AWS is required to download pkl files from the S3 bucket. This is done typically using cloud-tool which will save the access token automatically
