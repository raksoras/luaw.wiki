#File Upload

Luaw supports multi-part file upload requests natively. Since user can potentially upload huge files, Luaw handles HTTP requests involving file upload in a special manner to conserve server memory. Specifically, unlike normal HTTP requests, Luaw does not completely parse and buffer HTTP request body for file upload requests. Instead it parses multi-part request only up to end of headers and then passes request object - with its body yet unread and unparsed - to user defined request handler. A file upload request handler is then expected to call `request:multipartIterator()` to get iterator that "pulls" chunks of multipart request body as they become available on request socket. Presumably request handler can then write these chunks to its local filesystem as they are received without having to buffer entire uploaded file in memory thereby conserving app server memory.

The multipart request iterator returns parsed token type along with the parsed chunk to let the application know which stage/state it's parser is in. Following are the possible token values: `MULTIPART_BEGIN`, `PART_BEGIN`,`PART_DATA`, `PART_END` and `MULTIPART_END`. `MULTIPART_BEGIN` is emitted once for the entire request, when the request parser starts to parse the multi-part body. It is followed by one `PART_BEGIN` per file uploaded (single request may contain more than one file upload) to mark the beginning of the each file being uploaded, followed by multiple `PART_DATA` tokens each accompanied by chunk of the file being uploaded, finally followed by `PART_END` to denote the end of the uploaded file. If there are more than one file being uploaded in the same request then this `PART_BEGIN (1)`, `PART_DATA (1+)`, `PART_END (1)` sequence is repeated for each file uploaded. Finally, it returns `MULTIPART_END` to notify end of thewhole request.

Here is the example from Luaw `samples` directory that explains how Luaw application can handle file upload request.

1. Create a file called `handler-fileupload-display.lua` in `webapps/myapp` directory and put following code in it. This handle will render file upload form that you will use to upload two files simultaneously
    ```Lua
    registerHandler {
        method = 'GET',
        path = 'showform',

        handler = function(req, resp, pathParams)
            return [[
            <!DOCTYPE html>
            <html lang="en">
                <head>
                    <meta charset="utf-8"/>
                    <title>upload</title>
                </head>
                <body>
                    <form action="/myapp/filesupload" method="post" enctype="multipart/form-data">
                        <p><input type="text" name="text1" value="text default">
                        <p><input type="text" name="text2" value="ABCD">
                        <p><input type="file" name="file1">
                        <p><input type="file" name="file2">
                        <p><button type="submit">Submit</button>
                    </form>
                </body>
            </html>
            ]]
        end
     }
```

2. Now create a file called `handler-fileupload-process.lua` in `webapps/myapp` and put following code in it. This is the actual resource handler that receives the files being uploaded.
    ```Lua
    local function append(buffer, str)
        if (str) then
            table.insert(buffer, str)
            table.insert(buffer, ", ")
        end
    end

    registerHandler {
        method = 'POST',
        path = 'filesupload',

        handler = function(req, resp, pathParams)
            if (req:isMultipart()) then
                local token, fieldName, fileName, contentType
                local buffer = {}
                for token, fieldName, fileName, contentType in req:multiPartIterator() do
                    append(buffer, tostring(token))
                    append(buffer, fieldName)
                    append(buffer, fileName)
                    append(buffer, contentType)
                    table.insert(buffer,"\n")
                end
                return table.concat(buffer)
            end
            return "Not a multi-part file upload"
        end
     }
    ```

3. Now point your browser to <http://localhost:7001/myapp/showform>. It should display a HTML form that allows you to upload two files simultaneously along with two usual text input fields. Fill those fields with some text, select two files from your local directory to upload and hit submit. See what happens :)
