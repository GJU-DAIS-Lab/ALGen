To demonstrate ALGen's data generation capabilities and support reproducible experimentation, four sample datasets (ALGen_real_network_18000.csv, ALGen_real_web_18000.csv, ALGen_synthetic_network_18000.csv, and ALGen_synthetic_web_18000.csv) were generated, covering the combinations of two security domains (network and web) and two generation modes (real and synthetic). Specifically, the datasets are referred to as real network dataset ($D_{RN}$), synthetic network dataset ($D_{SN}$), real web dataset ($D_{RW}$), and synthetic web dataset ($D_{SW}$).

Each dataset contains 18,000 labeled event records, consisting of 9,000 benign events and 9,000 attack events. The attack events are evenly distributed across six supported attack types, with 1,500 records per attack type. Consequently, each dataset contains seven event classes, including the benign class. Table~\ref{tab:sample_generated_datasets} summarizes the four datasets.

\begin{table}[htbp]
\centering
\caption{Overview of the four sample datasets generated using ALGen.}
\label{tab:sample_generated_datasets}
\resizebox{\linewidth}{!}{%
\scriptsize
\begin{tabular}{lcccccccccccccc}
\hline
\textbf{Dataset} &
\textbf{Mode} &
\textbf{Benign} &
\textbf{HULK} &
\shortstack{\textbf{UDP}\\\textbf{Flood}} &
\shortstack{\textbf{SYN}\\\textbf{Flood}} &
\textbf{Slowloris} &
\shortstack{\textbf{Nmap}\\\textbf{SYN}} &
\shortstack{\textbf{Nmap}\\\textbf{NULL}} &
\shortstack{\textbf{Command}\\\textbf{Injection}} &
\shortstack{\textbf{SQL}\\\textbf{Injection}} &
\shortstack{\textbf{Blind SQL}\\\textbf{Injection}} &
\shortstack{\textbf{DOM-based}\\\textbf{XSS}} &
\shortstack{\textbf{Reflected}\\\textbf{XSS}} &
\shortstack{\textbf{Stored}\\\textbf{XSS}} \\
\hline
Real-Network ($D_{RN}$)      & Real      & 9,000 & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 & 0     & 0     & 0     & 0     & 0     & 0 \\
Synthetic-Network ($D_{SN}$) & Synthetic & 9,000 & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 & 0     & 0     & 0     & 0     & 0     & 0 \\
Real-Web ($D_{RW}$)         & Real      & 9,000 & 0     & 0     & 0     & 0     & 0     & 0     & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 \\
Synthetic-Web ($D_{SW}$)    & Synthetic & 9,000 & 0     & 0     & 0     & 0     & 0     & 0     & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 & 1,500 \\
\hline
\end{tabular}%
}
\end{table}
