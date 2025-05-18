**Price Boundary Test**

_When asked to assign the price of the selected destination, you'll be given a range you can't go below and a range you can't go above or
the program will present an [Invalid Price] message. But, if price lies within the two boundaries the program displays a [Valid Price] message._

if price < bound_1 or price > bound_2:
                print("\n   [Invalid Price]")
            else:
                print("\n   [Valid Price]")
                bool_intloop = False
                return price