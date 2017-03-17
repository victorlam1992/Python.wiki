    from random import randint

# Generates a number from 1 through 10 inclusive
    random_number = randint(1, 10)

    guesses_left = 3
# Start your game!
    while guesses_left > 0:
        guess = int(raw_input("Your guess: "))
        if guess == random_number:
            print "You win!"
            break
        else:
            guesses_left -= 1
            if guesses_left > 0:
                print "Try again! You have %i chances left!" % guesses_left
    else:
        print "You lose."
        