# راهنمای اجرای ابزارها از طریق افزونه (JSONL)

برای اجرای هر ابزار، **فقط یک بلوک کد JSONL کامل** (با `call_id` یکتا) تولید کن. افزونه مرورگر آن را به‌صورت خودکار اجرا می‌کند و نتیجه را در همین گفتگو برمی‌گرداند.

```jsonl
{"type":"function_call_start","name":"TOOL_NAME","call_id":1}
{"type":"parameter","key":"PARAM_NAME","value":"PARAM_VALUE"}
{"type":"function_call_end","call_id":1}
```

---

## ۱. سیستم فایل (`filesystem`)

| نام ابزار (`name`) | کارکرد |
|---|---|
| `filesystem.read_text_file` | خواندن محتوای متنی یک فایل |
| `filesystem.read_media_file` | خواندن فایل رسانه‌ای (تصویر/صوت) |
| `filesystem.read_multiple_files` | خواندن هم‌زمان چند فایل |
| `filesystem.write_file` | ساخت یا بازنویسی فایل متنی |
| `filesystem.edit_file` | ویرایش بخشی از فایل متنی |
| `filesystem.create_directory` | ساخت پوشه جدید |
| `filesystem.list_directory` | فهرست فایل‌ها و پوشه‌های یک مسیر |
| `filesystem.list_directory_with_sizes` | فهرست فایل‌ها و پوشه‌ها همراه با حجم |
| `filesystem.directory_tree` | نمایش ساختار درختی پوشه |
| `filesystem.move_file` | جابه‌جایی یا تغییر نام فایل/پوشه |
| `filesystem.search_files` | جستجوی فایل‌ها بر اساس الگو |
| `filesystem.get_file_info` | دریافت اطلاعات و متادیتای فایل یا پوشه |
| `filesystem.list_allowed_directories` | نمایش مسیرهای مجاز برای دسترسی فایل |

---

## ۲. اجرای محلی و تست (`relayforge-limited-runner`)

| نام ابزار (`name`) | کارکرد |
|---|---|
| `relayforge-limited-runner.relay_shell_check` | بررسی نسخه Python و PowerShell |
| `relayforge-limited-runner.runner_health` | بررسی سلامت Runner و تعداد کارهای فعال |
| `relayforge-limited-runner.runner_capabilities` | فهرست مسیرها، محدودیت‌ها و قابلیت‌های Runner |
| `relayforge-limited-runner.run_python` | اجرای فایل پایتون مجاز (`file_path`) |
| `relayforge-limited-runner.run_node` | اجرای فایل Node.js مجاز (`file_path`) |
| `relayforge-limited-runner.run_powershell` | اجرای پروفایل مجاز (`version`, `location`, `list`, `processes`, `script`, `build`, `test`) |
| `relayforge-limited-runner.run_tests` | اجرای تست‌های پروژه (`unittest`, `pytest`, `node`, `npm`) |
| `relayforge-limited-runner.git_command` | اجرای دستور خواندنی Git (`status`, `diff`, `log`, `branch`) |
| `relayforge-limited-runner.install_dependencies` | نصب وابستگی‌ها (`npm`, `pip`) |
| `relayforge-limited-runner.start_process` | اجرای ناهمزمان سرویس (`python`, `node`, `powershell`) |
| `relayforge-limited-runner.get_process_status` | بررسی وضعیت اجرای پروسه (`execution_id`) |
| `relayforge-limited-runner.stop_process` | توقف پروسه در حال اجرا (`execution_id`) |

---

## ۳. صفحه‌بندی پاسخ ایجنت‌ها (`relayforge-pager`)

| نام ابزار (`name`) | کارکرد |
|---|---|
| `relayforge-pager.relay_pager_request` | ثبت درخواست دریافت پاسخ کامل از چت یک ایجنت مجاز با `marker` یکتا |
| `relayforge-pager.relay_pager_status` | بررسی وضعیت آماده شدن پاسخ (`capture_id`) |
| `relayforge-pager.relay_pager_page` | خواندن یک صفحه مشخص از پاسخ (`capture_id`, `page`) |
| `relayforge-pager.relay_pager_fixture` | تولید داده تستی برای آزمایش صفحه‌بندی |
| `relayforge-pager.relay_pager_discard` | حذف پاسخ ذخیره‌شده یا لغو درخواست (`capture_id`) |

---

## ۴. مرورگر (`Browser`)

| نام ابزار (`name`) | کارکرد |
|---|---|
| `browser_list_tabs` | فهرست تب‌های باز مرورگر |
| `browser_snapshot_tab` | دریافت اسنپ‌شات متنی/ساختاری از محتوای یک تب |
| `browser_interact_tab` | تعامل با تب (کلیک، تایپ، ارسال پیام در تب ایجنت دیگر) |
| `browser_open_tab` | باز کردن یک آدرس جدید در تب مرورگر |
| `browser_close_tab` | بستن یک تب مشخص |
| `browser_screenshot_tab` | گرفتن اسکرین‌شات از تب |

---

## ۵. ارتباط با Antigravity و Codex (`AI-CENTER`)

| نام ابزار (`name`) | کارکرد |
|---|---|
| `AI-CENTER.antigravity_send` | ارسال پیام به گفتگوی مشخص در Antigravity (`conversation_id`, `message`, `sender`, `tab_url`) |
| `AI-CENTER.antigravity_read_reply` | خواندن آخرین پاسخ Antigravity (`conversation_id`) |
| `AI-CENTER.codex_send` | ارسال پیام به Codex (`session_id`, `message`, `sender`) |
| `AI-CENTER.codex_read_reply` | خواندن آخرین پاسخ Codex (`session_id`) |
