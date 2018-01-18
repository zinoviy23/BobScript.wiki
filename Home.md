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

### Добавление методов к объекту
```
math = 'math object'

// add frac to math
func math.frac(n)
    if n == 0
        return 1
    else
        return this.frac(n - 1) * n
    end
end

// add gcd to math
func math.gcd(a, b)
    if b == 0
        return a
    else
        return this.gcd(b, a % b)
    end
end

// add pi to math
func math.pi()
    return 3.14159265359
end

// add circleArea to math
func math.circleArea(r)
    return r * r * this.pi()
end

// add pow to math
func math.pow(a, b)
    if b == 0
        return 1
    end
    tmp = this.pow(a, b / 2)
    tmp = tmp * tmp
    if b % 2 == 1
        tmp = tmp * a
    end
    return tmp
end

// add pow2 to math
func math.pow2(a)
    f = |item| -> this.pow(2, item)
    return f(a)
end

// check
println(math.frac(5))
println(math.gcd(10, 15))
println(math.pi())
println(math.circleArea(2.0))
println(math.pow(2, 10))
println(math.pow2(9))
println(math)
```