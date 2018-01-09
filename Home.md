Welcome to the BobScript wiki!

### Справка
1. [Циклы](https://github.com/zinoviy23/BobScript/wiki/%D0%A6%D0%B8%D0%BA%D0%BB%D1%8B)
1. [Массивы](https://github.com/zinoviy23/BobScript/wiki/%D0%9C%D0%B0%D1%81%D1%81%D0%B8%D0%B2%D1%8B)

## ключевые слова
**if**

**while**

**end**

**func**

**return**

**for**

**array**

**else**

**elif**

**break**

**continue**

## примеры

### Hello, World!
```
print('Hello, world!')
```
### Пример ввода
```
cnt = parseInt(readLine())
for (i = 0; i < cnt; i += 1)
  print('*')
  print(i)
end
```

### Факториал
```
func fac(n)
  if n == 0
    return 1
  end
  return fac(n - 1) * n
end

print('Enter the number')
n = parseInt(readLine())
print(fac(n))
```