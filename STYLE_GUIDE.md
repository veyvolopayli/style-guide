# Руководство по стилю кода  
*(Вариант 6)*

## 1. Обработка ошибок и исключений
- Все потенциально опасные операции помещаются в `try / except`.
- Не использовать пустой `except:`.
- Ошибки логировать и выводить понятное сообщение.

```python
import logging
logger = logging.getLogger(__name__)

def divide(a, b):
    try:
        return a / b
    except ZeroDivisionError as e:
        logger.error(f"Ошибка деления: {e}")
        return None
