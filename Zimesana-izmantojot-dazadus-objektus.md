\documentclass{beamer}
\usepackage[utf8]{inputenc}
\usepackage{circuitikz}

\title{108-W6-P1}
\author{Roberts Mukans}
\date{March 2018}

\begin{document}

\begin{frame}{Tabula}

\begin{tabular}{|c|c|}    
\hline
$x$ & $y$ \\\hline
$1$ & $2$ \\\hline
$2$ & $4$ \\\hline
$3$ & $9$ \\\hline
\cdots & \cdots \\\hline
$99$ & $9801$ \\\hline


    
\end{tabular}   
\end{frame}


\begin{frame}{Sistēma}

$$-1\cdot i1 + 1\cdot i2 + 0\cdot is2 = 0$$
$$0\dot i1 + 0\cdot i2 + 1\cdot i3 + 1\cdot is2 = is$$
$$1\cdot(i1\cdot r1) + 1\cdot(i1\cdot r2) + 0 + 0 = us$$
$$0\cdot r1 + 1\cdot(i1\cdot r2) + 1\cdot(i3\cdot r3) + 0 = us2$$

    
\end{frame}


\begin{frame}{Shēma}
\begin{center}
\begin{circuitikz}
\draw
(0,2) to [american voltage source, l_ = 
$U_s$] (0,0)
(0,2) to [] (1,2)
(1,2) to [european resistor, l=$R_1$]
(3,2)
(3,2) to [european resistor, l_=$R_2$]
(3,0)
(0,0) to [] (3,0)
(3,2) to [american voltage source, 
l=$U_s_2$] (5,2)
(5,2) to [european resistor,l=$R_3$] (5,0)
(3,0) to [] (5,0)
(3,0) to [american current source, l_ =
$i_s$] (5,2)




\end{circuitikz}
\end{center}

\end{frame}


\end{document}
