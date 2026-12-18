# Simul2000 · Simulations in Statistics

An interactive teaching program on simulation techniques in statistics, by Marcello Chiodi (Università di Palermo).
The original version, written in Visual Basic, dates from 1995–2003; this is its rewrite for the web browser (2026), in Italian and English.

What's new, December 2026: new modules added: interactive GLMs and IWLS step by step; overdispersion is now handled too.
In the new version, the browser remembers the last language used and starts in that language.

The simulations show the individual samples and their estimates dynamically, compared with the true values of the parameters, as an intuitive way into sampling distributions, the central limit theorem and inference in regression.
Points can also be entered interactively for a linear regression and, in another module, for a GLM; in addition, the individual iterations of the IWLS method are shown graphically.## Opening it

Every page is a single self-contained HTML file: nothing needs to be installed.

- Italian version: open `index.html`.
- English version: open `en/index.html`.

Each page has a button at the top to switch to the same page in the other language, a “? Help” button that opens the help page of the module, a “Main menu” button, a choice of light or dark background (the background and the language used last are remembered by the browser, so a user who left the program in English starts again from the English main page; on the first visit the program starts in English unless the browser is set to Italian), and (in the modules) a “Save image” button that saves the charts together with the parameters and results of the simulation.

The pages also work offline; without a connection the browser simply uses its system fonts.

## Modules

| File | Module |
| --- | --- |
| `simul_univariata.html` | Random number generation from ten univariate distributions, with an X² goodness-of-fit test |
| `simul_medie.html` | Sampling distributions of means |
| `simul_montecarlo.html` | Monte Carlo integration (hit or miss and sample-mean methods) |
| `simul_inversione.html` | Generation methods: inverting the distribution function |
| `simul_regressione.html` | Simulation of regression relationships, with L<sub>p</sub>-norm regression |
| `simul_glm.html` | Simulation of generalised linear models |
| `simul_arma.html` | Simulation of ARMA and ARIMA models |
| `simul_bivariate.html` | Simulation of bivariate distributions, with a three-dimensional histogram |
| `simul_regressione_interattiva.html` | Interactive linear regression |
| `simul_massima_verosimiglianza.html` | New module: the arithmetic mean and the maximum likelihood estimator compared |
| `simul_glm_interattivo.html` | New module: interactive generalised linear models (logistic, Poisson, gamma); points are added and dragged, the estimated curve and the confidence band for the mean are updated |
| `simul_iwls.html` | New module: IWLS step by step in GLMs, fitting a GLM by iteratively reweighted least squares, on simulated data or your own data (.csv file or pasted) |
| `aiuto.html` | General help |
| `aiuto_*.html` | Help for each module: what it shows, how to use it, teaching suggestions, technical details |
| `simul2000_guida.html` | The original online help, recovered from the WinHelp file |
| `helpsimul2003.pdf` | The 2003 manual (in Italian), with screenshots of the original program |

## Technical notes

- Pseudo-random numbers are generated in the browser with a multiplicative congruential generator (Park and Miller); the same seed repeats the same simulation.
- No data is sent anywhere: all computation happens on the user’s computer.

## Contact

Marcello Chiodi · marcello.chiodi@unipa.it · http://www.marcellochiodi.com
