Welcome to the BobScript wiki!

## ключевые слова
**if**

**while**

**end**

**func**

**return**

**for**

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