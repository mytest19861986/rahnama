# راهنمای سریع اجرای ابزارها برای ایجنت‌ها (JSONL)

هر ایجنت (ChatGPT، Gemini، Qwen، GLM) به **همین مجموعه ابزارهای MCP** دسترسی دارد. برای اجرای هر کار، **فقط یک بلوک کد JSONL کامل** صادر کن؛ افزونه آن را اجرا کرده و نتیجه واقعی را برمی‌گرداند.

```jsonl
{"type":"function_call_start","name":"TOOL_NAME","call_id":1}
{"type":"parameter","key":"KEY","value":"VALUE"}
{"type":"function_call_end","call_id":1}
```

| دسته | ابزار (`name`) | پارامتر اصلی | کاربرد |
|---|---|---|---|
| **فایل پروژه** | `filesystem.list_directory` | `path` | دیدن فایل‌های یک پوشه (مثلاً `D:\test\manbot`) |
| **فایل پروژه** | `filesystem.read_text_file` | `path` | خواندن متن فایل |
| **فایل پروژه** | `filesystem.write_file` | `path`, `content` | نوشتن یا به‌روزرسانی فایل |
| **فایل پروژه** | `filesystem.edit_file` | `path`, `edits` | ویرایش بخشی از فایل |
| **اجرا و تست** | `relayforge-limited-runner.run_tests` | `runner`, `working_directory` | اجرای تست (`pytest`/`unittest`/`node`/`npm`) |
| **اجرا و تست** | `relayforge-limited-runner.run_python` | `file_path`, `working_directory` | اجرای اسکریپت پایتون |
| **اجرا و تست** | `relayforge-limited-runner.git_command` | `command`, `working_directory` | دستورات Git (`status`/`diff`/`log`/`add`/`commit`/`push`) |
| **ارتباط با ایجنت دیگر** | `browser_list_tabs` | — | پیدا کردن تب ایجنت دیگر (Gemini/Qwen/GLM/ChatGPT) |
| **ارتباط با ایجنت دیگر** | `browser_interact_tab` | `tabId`, ... | ارسال پیام به تب ایجنت دیگر |
| **ارتباط با ایجنت دیگر** | `browser_read_tab` / `browser_snapshot_tab` | `tabId` | خواندن پاسخ از تب ایجنت دیگر |
| **پاسخ بلند ایجنت** | `relayforge-pager.relay_pager_request` | `agent`, `marker` | دریافت صفحه‌بندی‌شده پاسخ بلند از ایجنت دیگر |
| **ارتباط با Antigravity** | `AI-CENTER.antigravity_send` | `conversation_id`, `message`, `sender`, `tab_url` | ارسال پیام/گزارش مانع به Antigravity |
| **ارتباط با Antigravity** | `AI-CENTER.antigravity_read_reply` | `conversation_id` | دریافت پاسخ Antigravity |

## قواعد اجرا
1. هیچ ادعایی بدون خروجی واقعی ابزار معتبر نیست.
2. اگر مسیر پروژه را گم کردی، اول فایل وضعیت پروژه (`STATUS.md` / `PHASE0_STATUS.md`) را با `filesystem.read_text_file` بخوان و به مسیر اصلی برگرد.
3. برای ارتباط با ایجنت‌های دیگر بدان که آن‌ها هم همین ابزارهای MCP را دارند؛ کافی است دستور واضح را از طریق `Browser` بفرستی.
4. هرجا به مانع فنی واقعی خوردی، از طریق `AI-CENTER.antigravity_send` به Antigravity پیام بده و با `AI-CENTER.antigravity_read_reply` پاسخش را بگیر.
