\documentclass{article}
\usepackage[utf8]{inputenc}
\usepackage{pgfplots}
\title{108-W4-P4-161RBC105}
\author{Roberts Mukāns }
\date{February 2018}

\begin{document}

\maketitle


\section*{Sigmoid orģinālfunkcija}
The sigmoid function is defined as follows $$ \sigma(x) = \frac{1}{1 + e^{-x}} $$ As represented in the following graph, it has small output changes in(0,1) when the input varies in. Mathematically the function is continuous. A typical sigmoid function is represented in the following graph



\newline
\begin{tikzpicture}
\begin{axis}
\addplot[color=red]{1/(1+exp(-x))};
\end{axis}
\end{tikzpicture}

\newpage
\section*{Sigmoid atvasināta funkcija}
$$ \frac{d\sigma}{dx} = \frac{e^{-x}}{(1 + e^{-x})^2} $$
\begin{tikzpicture}
\begin{axis}
\addplot[color=red]{e^(-x)/(1 + e^(-x)^2)};
\end{axis}
\end{tikzpicture}
\end{document}
