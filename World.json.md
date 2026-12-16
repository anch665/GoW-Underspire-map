# Дешифровка World.json — Gems of War

## Описание

Инструкция по дешифровке файла `World.json` из игры **Gems of War** с использованием **Frida** — инструмента динамической инструментации.

Файл `World.json` хранится в зашифрованном виде в кэше игры. Шифрование выполняется методом XOR с ключом, генерируемым алгоритмом `CryptKeeper.GetHomeKey()`. Вместо реверса алгоритма мы перехватываем расшифрованные данные напрямую в памяти процесса.

---

## Требования

### Обязательные
- **Windows 10/11** (64-bit)
- **Gems of War** — установленная и запущенная игра
- **Python 3.8+** — для установки Frida
- **Frida** — инструмент динамической инструментации

### Опциональные
- **Visual Studio Code** или любой редактор кода
- **jq** или **Python** — для проверки JSON

---

## Установка

### Шаг 1: Установка Python

Если Python ещё не установлен:

1. Скачайте с официального сайта: https://www.python.org/downloads/
2. При установке **обязательно** отметьте галочку **"Add Python to PATH"**
3. Проверьте установку:
   ```powershell
   python --version
   ```

### Шаг 2: Установка Frida

Откройте **PowerShell** (обычный режим) и выполните:

```powershell
pip install frida frida-tools
```

Проверьте установку:
```powershell
frida --version
```

Должна появиться версия, например: `17.31.1`

### Шаг 3: Подготовка рабочей папки

Создайте папку для работы:
```powershell
mkdir C:\GoW_Decrypt
cd C:\GoW_Decrypt
```

---

## Пошаговая инструкция

### Шаг 1: Запуск игры

1. Запустите **Gems of War**
2. Дождитесь полной загрузки до **главного меню**
3. **Войдите в аккаунт** (это важно — World.json загружается при входе)

### Шаг 2: Получение PID процесса игры

Откройте **PowerShell** и выполните:

```powershell
tasklist | findstr GemsOfWar
```

Вы увидите что-то вроде:
```
GemsOfWar.exe                 1268 Console                    1   672 632 КБ
```

Запомните **PID** (в примере — `1268`).

### Шаг 3: Создание hook-скрипта

Создайте файл `extract_decrypted.js` в папке `C:\GoW_Decrypt`:

```javascript
const mod = Process.enumerateModules().find(m => m.name.toLowerCase().includes('gameassembly'));
const base = mod ? mod.base : null;
console.log('GameAssembly.dll base =', base);

if (!base) {
    console.log('❌ GameAssembly.dll not found');
} else {
    let callCount = 0;
    
    function hookRva(rva, name, opts) {
        const addr = base.add(rva);
        console.log(`[+] Hooking ${name} at ${addr}`);
        Interceptor.attach(addr, {
            onEnter(args) {
                if (opts && opts.onEnter) opts.onEnter.call(this, args);
            },
            onLeave(retval) {
                if (opts && opts.onLeave) opts.onLeave.call(this, retval);
            }
        });
    }

    // Перехватываем GoToWork(string) и сохраняем результат
    hookRva(0x616590, 'CryptKeeper.GoToWork(string)', {
        onEnter(args) {
            const ptr = args[0];
            if (!ptr || ptr.isNull()) return;
            const len = ptr.add(0x08).readS32();
            if (len <= 0 || len > 50000000) return;
            this.inputLen = len;
            console.log(`\n[+] GoToWork(string) вход: ${len} байт`);
        },
        onLeave(retval) {
            const ptr = retval;
            if (!ptr || ptr.isNull()) return;
            const len = ptr.add(0x08).readS32();
            if (len <= 0 || len > 50000000) return;
            
            callCount++;
            console.log(`[+] GoToWork(string) выход: ${len} байт (вызов #${callCount})`);
            
            // Если это большой файл (World.json), сохраняем
            if (len > 1000000) {
                console.log('[+] Сохраняем расшифрованный JSON...');
                
                // Читаем строку посимвольно (UTF-16 LE)
                const chars = ptr.add(0x0C).readUtf16String(len);
                
                // Сохраняем в файл
                const fs = new File('C:\\GoW_Decrypt\\World_DECRYPTED.json', 'wb');
                if (fs) {
                    fs.write(chars);
                    fs.flush();
                    fs.close();
                    console.log(`[+] ✅ Сохранено ${chars.length} символов в World_DECRYPTED.json`);
                    console.log(`[+] Начало файла: ${chars.substring(0, 200)}`);
                } else {
                    console.log('[-] ❌ Не удалось открыть файл для записи');
                }
            }
        }
    });

    console.log('\n[*] Hooks installed. Waiting for GoToWork calls...\n');
}
```

**Важно:** измените путь сохранения файла в строке:
```javascript
const fs = new File('C:\\GoW_Decrypt\\World_DECRYPTED.json', 'wb');
```
на нужный вам путь.

### Шаг 4: Запуск Frida

В **PowerShell** выполните:

```powershell
cd C:\GoW_Decrypt
frida -p 1268 -l extract_decrypted.js
```

Где `1268` — PID процесса игры (из Шага 2).

### Шаг 5: Ожидание дешифровки

После запуска вы увидите:

```
Attaching...
GameAssembly.dll base = 0x67990000
[+] Hooking CryptKeeper.GoToWork(string) at 0x67fa6590

[*] Hooks installed. Waiting for GoToWork calls...
```

Теперь в игре **перезагрузите данные** или **перезайдите в аккаунт**. Это вызовет загрузку World.json.

### Шаг 6: Получение результата

В консоли Frida появится:

```
[+] GoToWork(string) вход: 5391033 байт
[+] GoToWork(string) выход: 5391033 байт (вызов #2)
[+] Сохраняем расшифрованный JSON...
[+] ✅ Сохранено 5391033 символов в World_DECRYPTED.json
[+] Начало файла: {"AvatarSkins":[{"FileBase":"1","Name":"[1BODY_NAME]",...
```

**Готово!** Файл `World_DECRYPTED.json` содержит полностью расшифрованные данные.

---

## Проверка результата

### Способ 1: PowerShell

```powershell
# Проверка валидности JSON
Get-Content "C:\GoW_Decrypt\World_DECRYPTED.json" | ConvertFrom-Json | Get-Member

# Количество записей в AvatarSkins
(Get-Content "C:\GoW_Decrypt\World_DECRYPTED.json" | ConvertFrom-Json).AvatarSkins.Count
```

### Способ 2: Python

```python
import json

with open("C:\\GoW_Decrypt\\World_DECRYPTED.json", "r", encoding="utf-8") as f:
    data = json.load(f)

print(f"✅ Валидный JSON!")
print(f"Ключи верхнего уровня: {list(data.keys())}")
print(f"Количество AvatarSkins: {len(data.get('AvatarSkins', []))}")
print(f"Пример записи: {json.dumps(data['AvatarSkins'][0], indent=2)}")
```

### Способ 3: jq (если установлен)

```powershell
Get-Content "C:\GoW_Decrypt\World_DECRYPTED.json" | jq '.AvatarSkins | length'
```

---

## Troubleshooting

### Проблема: `Failed to attach: unable to allocate target memory`

**Решение:** Запустите PowerShell **от имени администратора**:
1. Нажмите **Win + X**
2. Выберите **"Windows PowerShell (Admin)"** или **"Терминал (Администратор)"**
3. Повторите команду `frida -p <PID> -l extract_decrypted.js`

### Проблема: `GameAssembly.dll not found`

**Решение:** Убедитесь, что игра полностью загружена и вы находитесь в главном меню.

### Проблема: Hook не срабатывает

**Решение:** 
1. Убедитесь, что вы **вошли в аккаунт** в игре
2. Попробуйте **перезайти в аккаунт** или **перезагрузить игру**
3. World.json загружается только при входе в аккаунт

### Проблема: Файл не сохраняется

**Решение:** 
1. Проверьте, что путь в скрипте существует
2. Убедитесь, что у вас есть права на запись в папку
3. Попробуйте сохранить в другую папку (например, `C:\Temp\`)

### Проблема: Frida не устанавливается

**Решение:**
```powershell
# Попробуйте с флагом --user
pip install --user frida frida-tools

# Или используйте конкретную версию
pip install frida==16.5.6 frida-tools==12.4.3
```


## Структура World.json

Расшифрованный файл содержит следующие основные разделы:

- **AvatarSkins** — скины аватаров
- **Troops** — войска
- **Kingdoms** — королевства
- **Items** — предметы
- **Traits** — черты
- **Spells** — заклинания
- **Events** — события
- **Quests** — квесты
- **Rewards** — награды

---

## Лицензия и отказ от ответственности

Эта инструкция предназначена **только для образовательных целей** и анализа собственных данных игры. Использование полученных данных может нарушать условия использования игры Gems of War.

---

## Контакты и поддержка

При возникновении проблем:
1. Проверьте раздел **Troubleshooting**
2. Убедитесь, что все требования выполнены
3. Проверьте версии Frida и Python

---

**Версия инструкции:** 1.0  
**Дата:** Декабрь 2026  
**Автор:** На основе анализа с использованием Frida, Cheat Engine, Il2CppDumper
