# -CIS567-integrated-lab-2
Week 7 Assignment - GitHub Lab Repository 2
user_input = input()

char_to_count, phrase = user_input.split(' ', 1)

count = phrase.count(char_to_count)

if count == 1:
    print(f"{count} {char_to_count}")
else:
    print(f"{count} {char_to_count}'s")
