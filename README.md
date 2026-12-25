# Домашняя работа 13
# Вариант 18
# Условие 
Написать программу, которая печатает слово, больше которого только самое короткое слово во введённой строке.
Для ввода строки с пробелами использовать функцию fgets().

![](13.png)

```c
int homework() {
    char str[256] = "";
    char* word, * first = NULL, * second = NULL;
    int len, min1 = 256, min2 = 256;

    puts("введите строку:");
    fgets(str, sizeof(str), stdin);

    word = strtok(str, " \t\n\r");

    while (word != NULL) {
        len = (int)strlen(word);

        if (len < min1) {
            min2 = min1;
            second = first;
            min1 = len;
            first = word;
        }
        else if (len > min1 && len < min2) {
            min2 = len;
            second = word;
        }

        word = strtok(NULL, " \t\n\r");
    }

    if (second != NULL)
        puts(second);
    else
        puts("нет подходящего слова");

    return 0;
```
