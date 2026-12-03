# חיבור ESP32-C3 ל-WSL דרך USB (usbipd)

עודכן: 3.12.2026 · נבדק על: Windows 11, usbipd-win 5.3.0, WSL2 Ubuntu (kernel 6.6.87.2), [[ESP32-C3 SuperMini]]

> **הכי חשוב:** לוח **חדש** מגיע עם flash ריק, נתקע בלולאת אתחול ומתנתק מה-USB כל ~2.7 שניות. אז `usbipd attach` נכשל עם `Device not found`. זו **לא** בעיית דרייבר, כבל או חומת אש.
> **הפתרון:** להכניס למצב הורדה (BOOT + RESET) **לפני** ה-attach.

## לוח חדש – פעם ראשונה
1. **מצב הורדה:** להחזיק **BOOT**, ללחוץ ולשחרר **RESET**, ואז לשחרר BOOT.
   (בלי כפתור RESET: לנתק USB, להחזיק BOOT, לחבר, לשחרר.)
2. **ב-PowerShell חדש:** למצוא את השורה עם `303a:1001` ואת ה-BUSID שלה:
   ```powershell
   usbipd list
   ```
3. **אם כתוב `Not shared`** – ב-PowerShell **כמנהל**:
   ```powershell
   usbipd bind --busid 3-4
   ```
4. **חיבור קבוע** (להשאיר את החלון פתוח; לא צריך מנהל):
   ```powershell
   usbipd attach --wsl --busid 3-4 --auto-attach
   ```
   צריך להופיע: `Device 3-4 is now attached.`
5. **ב-WSL:** `ls -l /dev/ttyACM0`
6. **הרשאות** (פעם אחת בלבד, ואז לפתוח טרמינל WSL חדש):
   ```bash
   sudo usermod -aG dialout $USER
   ```
   אם `id` עדיין לא מראה `dialout`: להריץ `wsl --shutdown` ב-Windows (סוגר את כל ה-WSL) ולחזור לשלב 4.
7. **צריבה** מתיקיית הפרויקט (צורב bootloader + טבלת מחיצות + אפליקציה):
   ```bash
   idf.py -p /dev/ttyACM0 flash
   ```
8. ללחוץ **RESET** פעם אחת אם הלוח נשאר במצב הורדה.

`3-4` הוא ה-BUSID במחשב של דרור ובשקע הנוכחי. בשקע או במחשב אחר – לבדוק ב-`usbipd list`.

## שימוש יומיומי (לוח שכבר נצרב)
- רק שלב 4. ה-`bind` נשמר גם אחרי הפעלה מחדש; ה-`attach` **לא** – להריץ שוב אחרי אתחול Windows או `wsl --shutdown`.
- `--auto-attach` עוקב אחרי **השקע**, לא אחרי הלוח. לוח אחר עשוי לדרוש `bind` משלו.
- כל עוד הלוח מחובר ל-WSL, אין אליו גישה מ-Windows (COM3). להחזרה: `Ctrl+C` בחלון, ואז `usbipd detach --busid 3-4`.

## תקלות
| מה רואים | סיבה | מה עושים |
|---|---|---|
| `Attach Request for 3-4 failed - Device not found` | הלוח מתנתק בלולאה | מצב הורדה, ואז attach |
| `invalid header: 0xffffffff` בסריאל | ה-flash ריק | מצב הורדה + צריבה מלאה |
| הלוח מופיע ונעלם ב-`usbipd list` | לולאת אתחול, קריסה או שינה עמוקה | מצב הורדה; אם ממשיך גם שם – כבל, שקע או לוח |
| `usbipd` is not recognized | הטרמינל נפתח לפני ההתקנה | טרמינל חדש, או `& "C:\Program Files\usbipd-win\usbipd.exe" list` |
| `Permission denied` על `/dev/ttyACM0` | המשתמש לא בקבוצת `dialout` | שלב 6 |
| `Not shared` | חסר bind ללוח או לשקע הזה | שלב 3 |
| attach נכשל בגלל timeout / חיבור | ייתכן שפורט 3240 חסום | `New-NetFirewallRule -DisplayName "usbipd" -Direction Inbound -Protocol TCP -LocalPort 3240 -Action Allow` (כמנהל) |
| צריבה נכשלת בחיבור ל-chip | האיפוס האוטומטי מנתק את ה-USB | מצב הורדה ידני + `esptool` עם `--before no_reset` |

### בדיקה מהירה: האם הלוח יציב?
ב-PowerShell, 15 שניות. אם מופיע `ABSENT` – הלוח מתנתק:
```powershell
1..75 | % { if (usbipd list | Select-String '303a:1001') {'ok'} else {'ABSENT'}; Start-Sleep -Milliseconds 200 } | group | select Count,Name
```

## שינה עמוקה בקושחת הצומת
בשינה עמוקה ה-USB של ה-C3 נכבה, ולכן `/dev/ttyACM0` **ייעלם** עד ההשכמה. זו התנהגות רגילה, לא תקלה.
- בפיתוח: לבטל את השינה, או להוסיף השהיה של כמה שניות אחרי האתחול.
- אם הלוח ישן ואי אפשר לצרוב: מצב הורדה.
- כדי לראות לוגים ב-USB: `CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y` ב-`sdkconfig`.

## מה קרה ב-3.12.2026
- לוח `E0:72:A1:6F:7E:68`: attach נכשל עם `Device not found`. הסריאל הראה `invalid header: 0xffffffff` והלוח התנתק כל ~2.7 שניות. הדרייברים היו תקינים (Microsoft `usbser` / `winusb`) ופורט 3240 היה נגיש מ-WSL.
- אחרי מצב הורדה: 0 ניתוקים ב-12 שניות, attach הצליח ו-`/dev/ttyACM0` הופיע.
- לוח `E0:72:A1:72:84:98`: התחבר והתנתק שוב ושוב קודם לכן. כנראה גם הוא ריק, **לא נבדק**.
- [ ] לאמת צריבה ראשונה
- [ ] לאמת שה-auto-attach מתחבר מחדש אחרי RESET

ראו גם: [[02-מהלך-הניסוי]] · [[software/README|Software]]
