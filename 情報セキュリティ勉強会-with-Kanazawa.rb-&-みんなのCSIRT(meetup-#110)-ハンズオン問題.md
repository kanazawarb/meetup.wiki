# Misc ジャンル入門
## ハンズオン Rubyの言語仕様

* Correct! を表示する入力を特定してください

```
line = gets

if line.match(/.*[a-z].*/) then
    puts "You can't use alphabets."
else
    if eval(line) == "kanazawarb" then
        # puts "FLAG{...}""
        puts "Correct!"
    else
        puts "Wrong..."
    end
end
```

## ハンズオン Rubyと正規表現

タイムアウトする入力値を発見してください  
(SECCON Beginners CTF 2021, Mail_Address_Validator より改題)
```
require 'timeout'

pattern = /\A([\w+\-].?)+@[a-z\d\-]+(\.[a-z]+)*\.[a-z]+\z/i
input = gets.chomp

begin
    Timeout.timeout(5) {
        if input =~ pattern
            puts "Valid mail address!"
        else
            puts "Invalid mail address!"
        end
    }
rescue Timeout::Error
    puts "Timeout!"
end
```

ヒント  
例: ^(a+)+$  
https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS

# Crypto ジャンル入門
## RSAの例
* 平文 m = 11 を暗号化する
* p = 11, q = 13 とする、ここで N = 11 * 13 = 143
* (p-1)(q-1) = 120 と互いに素な e を 7 とする
* 7d ≡ 1 (mod 120)
* 7 * 103 = 721 mod 120 = 1 なので d = 103 である

* 暗号化: Enc(11) = 11^7 mod 143 = 132
* 復号: Dec(132) = 132^103 mod 143 = 11

## ハンズオン RSA

以下の条件に基づいて、平文を特定してください
* N = 161
* 暗号文 = 152
* e = 19