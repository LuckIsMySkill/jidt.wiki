The script [Calc v3a.py](https://github.com/LuckIsMySkill/jidt/blob/master/demos/python/Daniel%20F%20Capstone%20S2%202020/Calc%20v3a.py) provides a means of testing JIDT's implementation of the KSG estimator for Mutual Information of mixed discrete-continuous datasets, by reproducing the plots in [Ross (2014)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0087357). It does this by creating synthetic data using the same distributions that he did, with a couple of additional options.

The calculator is initialised with imports, the most significant of which is JPype (used to interface Python with Java.) 
It also relies on the presence of DataGenerators.py, IntegralSquare.py and IntegralGaussian.py in the same directory. Those files are preset with Ross' parameter values, however you may change them at will to explore different types of Gaussian or square wave. You will need to change the directories in lines 11-12 to match your own setup, by replacing everything up to Capstone JL with the path to your **root** JIDT directory. 

There are also a number of defaults in the main file. Line 14:
> type_output=2
This value may be set to 0 (output to csv file in working directory) or 1 (plots with error bars instead of error area)

The next parameter to change is the size and reps of the experiment (lines 61-62.) To replicate Ross exactly, use size=10000 or size=400 in line 62.

The file may then be run and prompts will appear to ask what type of data is required. By entering '1' at the first prompt (without quotes), you should obtain a plot that looks like this:

![Square Wave, N=10000](https://github.com/LuckIsMySkill/jidt/blob/master/demos/python/Daniel%20F%20Capstone%20S2%202020/MI%2010000%20Square.png) 

If you have set up the [Integral_square.py](https://github.com/LuckIsMySkill/jidt/blob/master/demos/python/Daniel%20F%20Capstone%20S2%202020/integral_square.py) file correctly, a dotted blue line should also appear on your plot to indicate the true value of the MI, calculated from the distributions by numerical integration.

By entering '0' at the first prompt and '0' at the second, you will obtain an analogous plot for Ross' Gaussian distributions.

By entering '0' at the first prompt and '1' at the second