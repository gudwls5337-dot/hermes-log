# Hermes Slack 연결 상태 리포트

- 생성 시각: 2026-07-20T09:00:58+09:00
- 전체 판정: 정상

## 점검 결과

| 항목 | 상태 |
|---|---|
| Hermes home | `C:\Users\user\AppData\Local\hermes` |
| config.yaml 존재 | 예 |
| .env 존재 | 예 |
| SLACK_BOT_TOKEN 설정 | 예 |
| SLACK_APP_TOKEN 설정 | 예 |
| Gateway 프로세스 실행 | 예 |
| Slack 인증 로그 | 예 |
| Slack Socket Mode 연결 로그 | 예 |
| Slack connected 로그 | 예 |

## Gateway status 출력

```text
Exception in thread Thread-4 (_readerthread):
Traceback (most recent call last):
  File "C:\Users\user\AppData\Roaming\uv\python\cpython-3.11-windows-x86_64-none\Lib\threading.py", line 1045, in _bootstrap_inner
    self.run()
  File "C:\Users\user\AppData\Roaming\uv\python\cpython-3.11-windows-x86_64-none\Lib\threading.py", line 982, in run
    self._target(*self._args, **self._kwargs)
  File "C:\Users\user\AppData\Roaming\uv\python\cpython-3.11-windows-x86_64-none\Lib\subprocess.py", line 1599, in _readerthread
    buffer.append(fh.read())
                  ^^^^^^^^^
  File "<frozen codecs>", line 322, in decode
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xbf in position 0: invalid start byte
Exception in thread Thread-6 (_readerthread):
Traceback (most recent call last):
  File "C:\Users\user\AppData\Roaming\uv\python\cpython-3.11-windows-x86_64-none\Lib\threading.py", line 1045, in _bootstrap_inner
    self.run()
  File "C:\Users\user\AppData\Roaming\uv\python\cpython-3.11-windows-x86_64-none\Lib\threading.py", line 982, in run
    self._target(*self._args, **self._kwargs)
  File "C:\Users\user\AppData\Roaming\uv\python\cpython-3.11-windows-x86_64-none\Lib\subprocess.py", line 1599, in _readerthread
    buffer.append(fh.read())
                  ^^^^^^^^^
  File "<frozen codecs>", line 322, in decode
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xbf in position 0: invalid start byte
✓ Windows login item installed: C:\Users\user\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\Hermes_Gateway.cmd
✓ Gateway process running (PID: 25168)
```
