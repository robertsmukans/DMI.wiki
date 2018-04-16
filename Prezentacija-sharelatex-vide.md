\documentclass{beamer}
\usepackage[utf8]{inputenc}
\usepackage{pgfplots}



\begin{document}

\begin{frame}
\frametitle{Sigmoid function}
The sigmoid function is defined as follows $$ \sigma(x) = \frac{1}{1 + e^{-x}} $$ As represented in the following graph, it has small output changes in(0,1) when the input varies in. Mathematically the function is continuous. A typical sigmoid function is represented in the following graph



\end{frame}


\begin{frame}
\frametitle{Sigmoid function grafiks}


\begin{tikzpicture}
\begin{axis}
\addplot[color=red]{1/(1+exp(-x))};
\addplot[color=red]{e^(-x)/(1 + e^(-x)^2)};
\end{axis}
\end{tikzpicture}

\end{frame}


 
\begin{frame}

\frametitle{ReLU function}
The sigmoid is not the only kind of smooth activation function used for neural networks.Recently a very simple function called rectified linear unit(ReLU) is simply defined as f(x)=max(0,x) and the nonlinear function is represented in the following graph. As you can see in the following graph, the function is zero for negatives values and it grows lineary for positive values
\end{frame}


\begin{frame}
\frametitle{ReLU function grafiks}

\begin{tikzpicture}
\begin{axis}
\addplot[color=red]{max(0,x)};
\addplot[color=red]{max(0,1)};
\end{axis}
\end{tikzpicture}

\end{frame}


\end{document}
