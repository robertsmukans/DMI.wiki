\documentclass{article}
\usepackage[utf8]{inputenc}
\usepackage{tikz}
\usepackage[english]{babel}
\usepackage[document]{ragged2e}
\usepackage{multicol}
\usepackage[a4paper, total={6in, 8in}]{geometry}


\begin{document}

\begin{small}


\emph{256 1.Analysis}

\vspace{10mm}

\begin{multicols}{3}

\setlength{\unitlength}{0.2cm}
\begin{picture}(2,4)
\thicklines
\qbezier(0.5,1)(4,7)(15,6)
\put(2,4){}
\put(1.1,2){\circle*{0.6}}
\put(1,0.5){$x_1$}
\put(6,5.3){\circle*{0.6}}
\put(5.2,3.8){$x_2$}
\put(15,6){\circle*{0.6}}
\put(14,4.5){$x$}


\end{picture}


\setlength{\unitlength}{1cm}
\thicklines
\begin{picture}(10,6)
\put(2,2.2){\line(0,-1){0.7}}
\put(2,2.2){\circle{4}}
\put(2,2.2){\circle*{0.1}}
\put(1.75,1.8){$1$}
\put(2,1.5){\circle*{0.1}}
\put(1.9,1.1){$0$}
\put(1.2,1.5){\line(1,0){2.1}}
\put(2,2.9){\circle*{0.1}}
\put(1.85,3){$N$}
\put(2.8,1.1){$x$}
\put(2.9,1.5){\circle*{0.1}}
\put(2.0,2.9){\line(2,-3){0.93}}
\put(0.5,1.5){$(a)$}
\put(4.3,1.4){$R$}


\end{picture}

\setlength{\unitlength}{1cm}
\thicklines
\begin{picture}(10,6)
\put(2,2.2){\circle{4}}
\put(2,1.5){\circle*{0.1}}
\put(1.9,1.1){$0$}
\put(1.2,1.5){\line(1,0){3}}
\put(2,2.9){\circle*{0.1}}
\put(1.85,3){$+\infty$}
\put(1.2,3){$-\infty$}
\put(2.85,1.15){$y$}
\put(4.1,1.5){\circle*{0.1}}
\put(2.95,1.5){\circle*{0.1}}
\put(2.0,2.9){\line(3,-2){2.1}}
\put(2.0,2.9){\line(2,-3){0.93}}
\put(4,1.15){$x$}
\put(0.5,1.5){$(b)$}
\put(4.3,1.4){$R$}
\put(2.7,2.5){$x*$}
\put(2.8,1.85){$y*$}
\put(2.65,2.45){\circle*{0.1}}
\put(2.64,1.95){\circle*{0.1}}
\put(-10,4){$\emph{Figure 1.24}$}
\put(-4,0){$\emph{Figure 1.25}$}
\put(0,0){$\emph{Distance function on the unit circle}$}

\end{picture}


\end{multicols}


\vspace{10mm}


The set R becomes a metric space by setting
\begin{center}
\begin{tabular}{|c|}    
\hline
 $d(x,y) := arc length between x and y on the unit circle Z$  \\\hline
\end{tabular} 
\end{center}
We agree on the convention


\begin{center} d(-\infty,\infty) := \pi

\end{center}

For example, we have d(+/-\infty,0) = \pi
Let (x) be a sequence of real numbers. The convergence

$$\lim_{n\to\infty} x(n)=x$$


with $-\infty <= x <= +\infty$ in the sense of the metric d on R menas that the corresponding points (x(n)) on the unit circle converge to the point x. This is equivalent to the classical notion of convergence (see 1.2.3).

\vspace{5mm}

In this manner, the classical notion of convergence to either finite or infinite values is given a uniform definition which derives from the metric notion of convergence in the metric space Z of the unit circle.

\vspace{5mm}

\newpage

\textbf{1.3.2.2 Special sets} 
\vspace{5mm}

Let M be subset of a metric space X.

\vspace{5mm}
\textbf{Bounded sets} : The non-empty set M is said be \emph{bounded},if there is a real number\\ R > 0 such that

\begin{center}
\begin{tabular}{|c|}    
\hline
 $d(x,y) <= R  for all x,y \in M.$  \\\hline
\end{tabular} 
\end{center}

The empty set is by definition bounded

\vspace{5mm}

\begin{multicols}{3}
\begin{tikzpicture}

$\draw[thick,->] (0,0) -- (2,0);$
$\draw[thick,->] (0,0) -- (0,2);$

\draw[black,thick,dashed] (1,1) circle (0.3cm);
\put(28,28){\circle*{1}}
\put(28,23){$a$}
\put(4,-20){$(a) X = R^2$}
\put(45,40){$U(a)$}




\end{tikzpicture}

\begin{tikzpicture}

$\draw[thick,->] (0,0) -- (2,0);$
$\draw[thick,->] (0,0) -- (0,2);$


\end{tikzpicture}
  
\begin{tikzpicture}

$\draw[thick,->] (0,0) -- (2,0);$
$\draw[thick,->] (0,0) -- (0,2);$
 
\put(-120,30){\circle*{1}}
\put(-10,3){$a$}


\end{tikzpicture}  
  
  
\end{multicols}


\end{small}



\end{document}
