```python
import json
import os
import sys
import urllib.request

client_id = "CLIENT_ID" # API 신청 페이지에서 복사
client_secret = "CLIENT_SECRET" # API 신청 페이지에서 복사

query = input("Enter keyword to search: ")
count = input("Enter results count to display: ")

encText = urllib.parse.quote(query)
url = "https://openapi.naver.com/v1/search/news.json?query=" + encText + "&display=" + count # json 결과
# url = "https://openapi.naver.com/v1/search/news.xml?query=" + encText + "&display=" + count # xml 결과

request = urllib.request.Request(url)
request.add_header("X-Naver-Client-Id",client_id)
request.add_header("X-Naver-Client-Secret",client_secret)
response = urllib.request.urlopen(request)

rescode = response.getcode()
if(rescode==200):
    response_body = response.read()
    print(json.dumps(json.loads(response_body.decode('utf-8')), ensure_ascii=False, indent=2))
else:
    print("Error Code:" + rescode)
```