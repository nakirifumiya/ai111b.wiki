# 期中作業：請繳交一份《程式專案+報告》！
### 題目:語言處理

原理
* 中翻日：
* 分詞：中文句子需要進行分詞，將句子劃分為一個個詞語或片語。
* 語言模型：根據中文語言模型，給出每個詞語在該句子中的可能性，以確定最可能的詞語組合方式。
* 語義分析：通過分析詞語之間的語義關係，了解句子的含義和語境。
* 翻譯規則：利用事先設定的翻譯規則，將中文詞語轉換為對應的英文詞語或短語。
* 生成翻譯：根據翻譯規則和語義分析的結果，生成最終的日文翻譯句子。

日翻中：

* 分詞：日文句子需要進行分詞，將句子劃分為一個個單詞或短語。
* 語言模型：根據日文語言模型，給出每個單詞在該句子中的可能性，以確定最可能的單詞組合方式。
* 語義分析：通過分析單詞之間的語義關係，了解句子的含義和語境。
* 翻譯規則：利用事先設定的翻譯規則，將日文單詞或短語轉換為對應的中文詞語。
* 生成翻譯：根據翻譯規則和語義分析的結果，生成最終的中文翻譯句子。

```py
import openai

def translate_text(text, source_lang, target_lang):
    openai.api_key = 'YOUR_API_KEY'  # 替换为你的OpenAI API密钥

    response = openai.Completion.create(
        engine="text-davinci-003",
        prompt=f"Translate the following {source_lang} text to {target_lang}: {text}",
        max_tokens=100,
        temperature=0.3,
        n=1,
        stop=None,
        log_level="info",
        logprobs=None,
        echo=True
    )

    translated_text = response.choices[0].text.strip()
    return translated_text

# 示例用法
source_text = '你好世界'  # 要翻译的中文文本
source_lang = 'zh'  # 中文
target_lang = 'ja'  # 日文

translated_text = translate_text(source_text, source_lang, target_lang)
print("翻译结果:", translated_text)
```