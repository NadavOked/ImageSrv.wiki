<div dir="rtl">

# מטריצת תאימות

**למי זה:** מי שמעריך אם ImageSrv מתאים לחומרה ולמערכות שלו, לפני התקנה.
**מה זה לא:** מדידה חדשה. כל שורה כאן **מצוטטת ממסמך אחר בריפו**, עם שמו ועם התאריך שהמקור מציין. מה שאין לו מקור כתוב אינו כאן.

## איך קוראים

| רמה | משמעות |
|---|---|
| **ברזל** | המקור אומר שנבדק על מחשב פיזי |
| **וירטואלי** | נבדק על ESXi, Hyper-V או QEMU, ולא על מחשב פיזי |
| **בקוד** | הקוד תומך בכך, והמקור אינו אומר שנבדק על חומרה |
| **לא נתמך** | המקור אומר שלא |
| **לא מתועד** | אין על זה מילה במסמכי הריפו. זה **אינו** "נתמך" וגם לא "לא נתמך" |

התאריכים הם של המקור. חלק מהם מספטמבר-אוקטובר 2026, ודגם חומרה שנבדק אז לא נבדק מחדש בכל גרסה. הרשימה "מה נבדק על ברזל" היא מה שנכתב, לא כל מה שנעשה.

## 1. השרת

| פריט | רמה | מה כתוב | מקור |
|---|---|---|---|
| מערכת הפעלה | בקוד | דביאן 13, מותקנת מה-ISO. אין התקנה על דביאן קיים ואין התקנה ברשת | [server-install.md](server-install), "איזו מכונה צריך"; [README](https://github.com/NadavOked/ImageSrv/blob/main/README.md) |
| קושחת ההתקנה | וירטואלי | ISO אחד שעולה ב-UEFI עם Secure Boot וגם ב-BIOS, בלי אינטרנט | [server-install.md](server-install), "התקנה מ-ISO" |
| התקנה מלאה מה-ISO | וירטואלי | עד מסך הסיום על ESXi (DHCP וגם כתובת סטטית) ועל Hyper-V, 24/10/2026 (v0.76.0-rc2 ו-rc3). **לא אומת:** שרת משני מה-ISO, וברזל | [server-install.md](server-install), "מה אומת" |
| התקנה מ-USB שנצרב בהעתקת קבצים (FAT32) | וירטואלי | נבדק ב-QEMU עם UEFI, בלי Secure Boot. לא נבדק על ברזל: Secure Boot, BIOS/CSM ו-USB שנצרב ב-Rufus | [server-install.md](server-install), "מה נבדק" |
| התקנה מ-USB שנצרב ב-DD | ברזל | "הדרך שנבדקה על ברזל" | [server-install.md](server-install), "מה נבדק" |
| השרת בזמן ריצה: Hyper-V, ESXi, ברזל | ברזל, וירטואלי | "השרת נבדק על Hyper-V, על ESXi ועל ברזל" (הכרעה, 13/10/2026) | [admin-guide-he.md](admin-guide-he), סעיף 6.4 |
| מינימום לבדיקות | בקוד | 2 ליבות, 4GB, דיסק 40GB, כרטיס רשת אחד | [server-install.md](server-install), "איזו מכונה צריך" |
| המלצה לייצור | לא מתועד כנבדק | 4 ליבות ומעלה, 16GB, NVMe של 2-4TB, שני כרטיסי רשת. הנימוק (דיסק השרת צוואר בקבוק מול 30 מחשבים) מופיע כסיכון, לא כמדידה | [server-install.md](server-install), "איזו מכונה צריך" |
| שרת וירטואלי: הגדרות המארח | וירטואלי | ESXi: `MAC address changes` ו-`Forged transmits` על Accept. Hyper-V: `MAC address spoofing`. לעדכון Windows במכונה: וירטואליזציה מקוננת | [admin-guide-he.md](admin-guide-he), סעיף 6.3 |
| מארח ESXi עם כרטיס Intel 82574L (דרייבר `ne1000`) | ידוע כבעיה | תקיעות קליטה שנמדדו ב-16/10/2026. מולטיקאסט אמיתי על כרטיס כזה נמדד ב-26/11 בלי תקיעה | [admin-guide-he.md](admin-guide-he), סעיף 6.4 |

## 2. מחשבי יעד: שיכפול ובנייה

| פריט | רמה | מה כתוב | מקור |
|---|---|---|---|
| מחשב שיכפול: קושחה | בקוד | Legacy BIOS (או CSM), דרישת רכש. אין מחשב שיכפול עם קושחת UEFI | [imagesrv-spec.md](imagesrv-spec), סעיף 4; [grub-generator.md](grub-generator) |
| מחשב בנייה: קושחה | ברזל | UEFI עם Secure Boot דלוק ו-PXE ראשון. שרשרת shim, GRUB והסוכן נבדקה על ברזל HP | [imagesrv-spec.md](imagesrv-spec), סעיפים 4 ו-23 |
| תפריט האתחול בקושחת UEFI | ברזל | `timeout=-1` מחזיק את התפריט על המסך. נצפה על שתי מכונות פיזיות, HP ולנובו, 30/08/2026 | [grub-generator.md](grub-generator), סעיף "מה עוד לא נבדק — וחייב להיבדק על חומרה", פריט 2 |
| Secure Boot בלנובו | ידוע כבעיה | ב-Lenovo אחד shim דחה את `bootmgfw.efi`, והמסך הישן אמר "No operating system found". הדיסק והמערכת שלמים. הפתרון בקונסולה: "הכשרת המחשב לאימג' בשחזור (עדכון UEFI db)" | [troubleshooting.md](troubleshooting) |
| מצב בקר SATA | בקוד | חובה AHCI. מצב Intel RST או VMD אינו נתמך, ו-Windows עלול לעלות למסך כחול `INACCESSIBLE_BOOT_DEVICE`. "טרם אומת על חומרה" | [server-install.md](server-install), "מצב SATA במחשב היעד" |
| Wake-on-LAN | ברזל | מחשב שיכפול: עובד, וההגדרה `Remote Wakeup Boot Source = Remote Server` נבדקה על **דגם אחד, HP Compaq 8100**. מחשב בנייה עם כרטיס Realtek RTL8168h: WoL לא העיר אותו (17/10/2026; הסיבה עוד לא ידועה) | [admin-guide-he.md](admin-guide-he), סעיפים 9.1 ו-9.3 |
| דגמים אחרים, מחשבי Dell | לא מתועד | אין מקור שאומר שנבדקו | |
| דיסקים: טבלת מחיצות | לא נתמך | GPT בלבד. אין MBR | [imagesrv-spec.md](imagesrv-spec), סעיף 4 |
| דיסקים: גודל | בקוד | 256, 500 ו-512GB מתועדים. "256GB" של שני יצרנים אינם שווים, ולכן יש מידה לכל אימג' | [imagesrv-spec.md](imagesrv-spec), סעיף 4 |
| דיסקים: מגירות | בקוד | מגירה נקבעת לפי פורט SATA. דיסק שאין ממנו לגזור חריץ (VM, NVMe) מדווח `port: null` וממשיך רגיל. שליפת מגירה רק במחשב כבוי | [agent.md](agent); [imagesrv-spec.md](imagesrv-spec), סעיף 4 |
| דיסק מקור מקומי עם 3 מגירות על מחשב שיכפול אמיתי | לא מתועד כנבדק | "על חומרה עוד לא" | [local-clone.md](local-clone), "מה לא נבדק עדיין על ברזל" |
| חבילות דרייברים של HP, Lenovo ו-Dell | בקוד | הכלי קורא חבילה של היצרן. "אף חבילה לא אומתה עדיין על ברזל" | [driver-packages.md](driver-packages) |
| דרייבר בקר אחסון שנדרש לעצם האתחול (Intel VMD או RST) | לא נתמך | אינו מוזרק היום, גם אם הוא בחבילה | [driver-packages.md](driver-packages); [server-install.md](server-install) |

## 3. מערכות הפעלה באימג'

| פריט | רמה | מה כתוב | מקור |
|---|---|---|---|
| Windows 11 | ברזל | מערכת ההפעלה המתועדת באימג'. קליטה עם כיווץ NTFS של דיסק 500GB נמדדה על ברזל ב-17/09/2026. אימג' Windows 11 25H2 עולה גם בלי שינוי בדרייבר האחסון (#1711) | [imagesrv-spec.md](imagesrv-spec), סעיף 4; [benchmarks.md](benchmarks), סעיף ג'; [admin-guide-he.md](admin-guide-he), סעיף 13.8 |
| Windows 10 ומה שלפניו | לא מתועד | המסמכים אומרים "Windows 11 או לינוקס" | [imagesrv-spec.md](imagesrv-spec), סעיף 4 |
| NTFS | בקוד | `partclone.ntfs`. מחיצה במצב שינה נקלטת דרך עותק זמני בזיכרון | [README](https://github.com/NadavOked/ImageSrv/blob/main/README.md) |
| BitLocker | בקוד | מועתק סקטור אחר סקטור, בלי פענוח ובלי כיווץ, ונרשם במניפסט. בדיקה שנכשלה עוצרת את הקליטה לפני ההעלאה | [README](https://github.com/NadavOked/ImageSrv/blob/main/README.md); [troubleshooting.md](troubleshooting) |
| לינוקס: ext4 | ברזל | שחזור על מחשב בנייה פיזי (20/11/2026; בבדיקה נמצא ששם המחשב לא נכתב, ותוקן ב-#3906). הרכבה וניתוק על מחשב שיכפול 1 (10/12/2026) | CHANGELOG.md, #3906 ו-#2820 |
| לינוקס: btrfs | ברזל, חלקי | הרכבה וניתוק על מחשב שיכפול 1 (10/12/2026). שחזור מלא על מכונה אמיתית: לא מתועד | CHANGELOG.md, #2820; [imagesrv-spec.md](imagesrv-spec), סעיף 23 |
| לינוקס: xfs | ברזל, חלקי | הרכבה וניתוק על מחשב שיכפול 1 (10/12/2026). הקליטה מכירה את `xfs` ו-LVM (PV שעבר את הבדיקה בלבד) | CHANGELOG.md, #2820; `agent/lib/capture/capturegate.sh` |
| מערכות קבצים אחרות | לא נתמך | ההודעה בקליטה: "נתמכות: ntfs, vfat, ext4, btrfs, xfs, LVM2_member", וכרך BitLocker נקלט גולמי. מחיצה אחרת אינה נקלטת | `agent/lib/capture/capturegate.sh` |
| אתחול כפול (dual-boot) | לא מתועד כנבדק | "נותר לברזל" | [imagesrv-spec.md](imagesrv-spec), סעיף 23 |

## 4. רשת

| פריט | רמה | מה כתוב | מקור |
|---|---|---|---|
| וילן הפצה נפרד, IGMP snooping עם querier, DHCP snooping, בלי 802.1X על פורטי ההפצה | בקוד | דרישות לפני ייצור | [README](https://github.com/NadavOked/ImageSrv/blob/main/README.md); [admin-guide-he.md](admin-guide-he), פרק 4 |
| סוויץ' Cisco | לא נבדק | המדריך הוא דוגמה. "אף שורה כאן לא הורצה על הסוויץ' של המכללה", והתחביר משתנה בין דגמים (2960, 9200, 9300) | [switch-setup-cisco.md](switch-setup-cisco) |
| סוויץ' של יצרן אחר | לא מתועד | | |
| כרטיס רשת 1Gb | ברזל, וירטואלי | התקרה כ-110MB/s של זרם דחוס. נמדד 106MB/s, 17/09/2026, במעבדה | [admin-guide-he.md](admin-guide-he), סעיף 9.5; [benchmarks.md](benchmarks) |
| 10Gb לשרת | לא מתועד כנבדק | מופיע בצ'קליסט ההפעלה כחלק מהמלצה | [imagesrv-spec.md](imagesrv-spec), סעיף 24 |
| IPv6 | לא נתמך | מנוע השידור מנתח כתובות כ-IPv4 בלבד | [trident.md](trident), סעיף 10 |

## 5. מה נבדק על ברזל, לפי מה שכתוב

| מכונה | מה נבדק | מקור |
|---|---|---|
| HP (מחשב בנייה, HP-BUILD-2) | קליטה עם כיווץ על 16GB זיכרון (03/11/2026); שרשרת Secure Boot | CHANGELOG.md, #2354; [imagesrv-spec.md](imagesrv-spec), סעיף 23 |
| HP Compaq 8100 | Wake-on-LAN | [admin-guide-he.md](admin-guide-he), סעיף 9.1 |
| מחשב שיכפול 2 (מעבד i5-650, דיסק APS-SL3N-512) | שיכפול מקומי 246MB/s, קליטה, בדיקות כתיבה | [benchmarks.md](benchmarks) |
| מחשב שיכפול 1 | הרכבת ext4, btrfs ו-xfs על הסוכן (10/12/2026). בספטמבר חזר לדיסק בכל אתחול בגלל סוללת BIOS (#419) | CHANGELOG.md, #2820; [imagesrv-spec.md](imagesrv-spec), סעיף 24 |
| Lenovo | תפריט GRUB במחשב פיזי (30/08/2026); דחיית shim של `bootmgfw.efi` | [grub-generator.md](grub-generator); [troubleshooting.md](troubleshooting) |

## מה חסר כאן, ואיך מוסיפים

מי שבדק דגם והתוצאה אינה כאן, יכול לדווח עליו בטופס הבאג של ה-Issues, עם הדגם, הקושחה, מערכת ההפעלה ומה עבד. דגם נכנס לטבלה רק עם מקור כתוב.
לשיתוף מרצון של דגמי דיסקים ומהירותם (ולא של מחשבים) ראו את הסעיף ב-[README](https://github.com/NadavOked/ImageSrv/blob/main/README.md).

</div>
