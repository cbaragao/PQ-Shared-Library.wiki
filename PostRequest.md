
# PostRequest

This function makes a POST request to a specified URL with the provided content.

## Syntax

```powerquery
PostRequest(SvcUrl as text, Content as text) as text
```

## Parameters

- `SvcUrl`: The URL to which the POST request will be made.
- `Content`: The content to be sent in the request body.

## Return Value

The function returns the response from the POST request as a text value.

## Example

```powerquery
=PostRequest("https://jsonplaceholder.typicode.com/posts", "{""title"":""foo"",""body"":""bar"",""userId"":1}")
```

This example makes a POST request to the specified URL with the provided content and returns the response.

The expected result is:

```json
{
    "title": "foo",
    "body": "bar",
    "userId": 1,
    "id": 101
}
```