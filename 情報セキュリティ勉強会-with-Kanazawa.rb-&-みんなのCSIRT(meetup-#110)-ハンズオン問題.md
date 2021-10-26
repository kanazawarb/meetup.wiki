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
