num = list()
while True:
    n = int(input('Enter a number: '))
    if n not in num:
        print('Successfully added value!!')
        num.append(n)
    else:
        print('Duplicate value...')
    resp = str(input('Do you want to continue?? [Y/N]'))
    if resp in 'Nn':
        break
num.sort()
print(f'The values ​​entered were {num}')
