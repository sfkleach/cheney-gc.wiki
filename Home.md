This is a tutorial implementation of [Cheney's algorithm](https://en.wikipedia.org/wiki/Cheney%27s_algorithm) for automatic garbage collection. It uses a [stripped down abstract machine](Abstract-Machine) to illustrate it.

# To run the demo

Clone the code locally. Although this project is managed using Poetry, that's only for development scripts, so you can ignore that for doing simple experiments.

At the command-line run:

```sh
python cheney.py --list
```

This command will list all the scenarios that are available. To understand what each scenario does, take a look at the comments in [cheny.py](/sfkleach/cheney-gc/blob/main/cheney.py). Then to run a particular scenario try this:

```sh
python cheney.py --scenario=NUMBER
```


# Useful links

* Google Slides presentation - https://docs.google.com/presentation/d/1Yf1IiNJShmSa6EiYTbCuC4OT0VfbHghJaW-wTg5rf6o
* My GitHub repo for the demo - https://github.com/sfkleach/cheney-gc
* Wikipedia page - https://en.wikipedia.org/wiki/Cheney%27s_algorithm
* Original ACM article - https://dl.acm.org/doi/pdf/10.1145/362790.362798

# Further reading

* "Garbage Collection: Algorithms for Automatic Dynamic Memory Management" by Richard Jones and Rafael Lins. 1996
* "The Garbage Collection Handbook" by Richard Jones. Not read this one but it is more up to date.