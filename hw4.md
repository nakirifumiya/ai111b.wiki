# 習題 4 -- 請呼叫 openai api 寫一個程式或系統

chatgpt的版本:

以下是一個使用Python和Beautiful Soup庫編寫的簡單爬蟲示例，用於獲取當天的天氣信息。請注意，由於每個網站的結構和數據可能不同，你需要根據你選擇的具體網站進行適當的修改。

```py
import requests
from bs4 import BeautifulSoup

def get_weather():
    # 發送HTTP請求獲取網頁內容
    url = 'https://www.example.com/weather'  # 替換為你要爬取的網站URL
    response = requests.get(url)

    # 使用Beautiful Soup解析網頁內容
    soup = BeautifulSoup(response.text, 'html.parser')

    # 查找包含天氣信息的元素或標籤
    weather_element = soup.find('span', class_='weather')  # 根據實際情況修改選擇器

    # 提取天氣信息
    weather = weather_element.text.strip()

    return weather

# 獲取天氣信息並打印
weather = get_weather()
print("今天的天氣是:", weather)
```
我自己修改後的版本:
```py
import requests

url = 'https://opendata.cwb.gov.tw/fileapi/v1/opendataapi/F-C0032-001?Authorization=CWB-415B8F3F-FA5B-47C0-934F-4675E781BFFC&format=JSON'
data = requests.get(url)   
data_json = data.json()   
location = data_json['cwbopendata']['dataset']['location']
weather = {}

for i in location:
    city = i['locationName']    
    wx8 = i['weatherElement'][0]['time'][0]['parameter']['parameterName']    
    maxt8 = i['weatherElement'][1]['time'][0]['parameter']['parameterName']  
    mint8 = i['weatherElement'][2]['time'][0]['parameter']['parameterName']  
    ci8 = i['weatherElement'][3]['time'][0]['parameter']['parameterName']    
    pop8 = i['weatherElement'][4]['time'][0]['parameter']['parameterName']   
    msg =f'{city}未來 8 小時{wx8}，最高溫 {maxt8} 度，最低溫 {mint8} 度，降雨機率 {pop8} %'
    try:
        weather[city]=msg  # 記錄地區和描述
    except:
        weather[city] = {}

show = ''
for i in weather:
    show = show + i + ','                         # 列出可輸入的縣市名稱  
show = show.strip(',')                            # 移除結尾逗號
a = input(f'請輸入下方其中一個縣市\n( {show} )\n')  # 讓使用者輸入縣市名稱
    
print(f'{a}，{weather[a]}。') 
```
Result:
```
請輸入下方其中一個縣市
( 臺北市,新北市,桃園市,臺中市,臺南市,高雄市,基隆市,新竹縣,新竹市,苗栗縣,彰化縣,南投縣,雲林縣,嘉義縣,嘉義市,屏東縣,宜蘭縣,花蓮縣,臺東縣,澎湖縣,金門縣,連江縣 )
臺中市
臺中市，臺中市未來 8 小時多雲時晴，最高溫 32 度，最低溫 30 度，降雨機率 20 %。
```