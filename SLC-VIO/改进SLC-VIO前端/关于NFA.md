https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/blob/maxi_add_comment/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1674038118066475404/6c3811f6_8668676.png "屏幕截图")
https://www.cnblogs.com/yunkaiL/p/11611020.html
![输入图片说明](https://foruda.gitee.com/images/1674038101665963847/53f8cea9_8668676.png "屏幕截图")

搜到这里也有NFA的代码
https://gitee.com/hanlipjz/ED_Lib/blob/master/NFA.cpp
![输入图片说明](https://foruda.gitee.com/images/1675684726361115371/18590c5c_8668676.png "屏幕截图")

https://www.cnblogs.com/Jessica-jie/p/7512152.html#:~:text=NFA%E8%AE%A1%E7%AE%97%EF%BC%9A%20%E8%8B%A5NFA%20%28r%29%20%E2%89%A4%20%CE%B5%EF%BC%8C%E9%82%A3%E4%B9%88%E5%8F%AF%E4%BB%A5%E8%AE%A4%E4%B8%BA%E7%BB%93%E6%9E%9C%E6%9C%89%E6%95%88%E3%80%82%20As%20stated%20before%2Cwe,%3D%201.%20%E5%85%B6%E4%B8%AD%EF%BC%8CE%E6%98%AF%E6%9C%9F%E6%9C%9B%E7%AE%97%E5%AD%90%EF%BC%8C1%E6%98%AF%E6%8C%87%E7%A4%BA%E7%AC%A6%E5%87%BD%E6%95%B0%EF%BC%8Cr%E6%98%AF%E8%80%83%E8%99%91%E7%9A%84%E7%9F%A9%E5%BD%A2%E9%9B%86%E5%90%88%EF%BC%8C%E8%80%8CI%E6%98%AFH0%E4%B8%8A%E7%9A%84%E9%9A%8F%E6%9C%BA%E5%9B%BE%E5%83%8F%E3%80%82%20%E8%AF%A5%E5%AE%9A%E7%90%86%E6%8C%87%E5%87%BA%E5%9C%A8%20contrario%20model%20H0%E4%B8%8A%E7%9A%84%CE%B5-meaningful%20%E7%9F%A9%E5%BD%A2%E7%9A%84%E5%B9%B3%E5%9D%87%E6%95%B0%E9%87%8F%E5%B0%8F%E4%BA%8E%CE%B5%E3%80%82
![输入图片说明](https://foruda.gitee.com/images/1675684875748932394/078a20ca_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675684859951091143/384033ea_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675684829139892255/7c9d8fc6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675684958223079508/832ae5db_8668676.png "屏幕截图")


NFA计算看来是LSD论文里面给出来的啊。
https://www.cnblogs.com/yunkaiL/p/11611020.html
![输入图片说明](https://foruda.gitee.com/images/1675685282084242099/69b7eb52_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675685270803559091/6643fc4f_8668676.png "屏幕截图")

https://blog.csdn.net/weixin_38258767/article/details/106190126
![输入图片说明](https://foruda.gitee.com/images/1675685441908182145/afc8f7dd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675685432993990056/ab4eac80_8668676.png "屏幕截图")


光流跟踪这里用NFA剔除掉一些跟踪后觉得无效的线
![输入图片说明](https://foruda.gitee.com/images/1675685928574302670/da1cba6d_8668676.png "屏幕截图")


EDLines的论文里面好像就有NFA
http://www.manongjc.com/detail/32-hevszjvrscmumue.html
![输入图片说明](https://foruda.gitee.com/images/1675688115387087387/df2b3168_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675688101005414491/59152fcf_8668676.png "屏幕截图")


EDLines的NFA好像也是学习LSD的
https://blog.csdn.net/West_brook/article/details/103086927
![输入图片说明](https://foruda.gitee.com/images/1675688212930719290/a8af6343_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675688202193273981/cfbd5cec_8668676.png "屏幕截图")


NFA检验里的一些关键函数
[图片上传中…(image-hWSqIcYbDBigZKyHasai)]


```
double NFALUT::nfa(int n, int k)
{
	static double inv[TABSIZE];   /* table to keep computed inverse values */
	double tolerance = 0.1;       /* an error of 10% in the result is accepted */
	double log1term, term, bin_term, mult_term, bin_tail, err, p_term;
	int i;

	/* check parameters */
	if (n<0 || k<0 || k>n || prob <= 0.0 || prob >= 1.0) return -1.0;

	/* trivial cases */
	if (n == 0 || k == 0) return -logNT;
	if (n == k) return -logNT - (double)n * log10(prob);

	/* probability term */
	p_term = prob / (1.0 - prob);

	/* compute the first term of the series */
	/*
	binomial_tail(n,k,p) = sum_{i=k}^n bincoef(n,i) * p^i * (1-p)^{n-i}
	where bincoef(n,i) are the binomial coefficients.
	But
	bincoef(n,k) = gamma(n+1) / ( gamma(k+1) * gamma(n-k+1) ).
	We use this to compute the first term. Actually the log of it.
	*/
	log1term = log_gamma2((double)n + 1.0) - log_gamma2((double)k + 1.0)
		- log_gamma2((double)(n - k) + 1.0)
		+ (double)k * log(prob) + (double)(n - k) * log(1.0 - prob);
	term = exp(log1term);

	/* in some cases no more computations are needed */
	if (double_equal(term, 0.0)) {              /* the first term is almost zero */
		if ((double)k > (double)n * prob)     /* at begin or end of the tail?  */
			return -log1term / M_LN10 - logNT;  /* end: use just the first term  */
		else
			return -logNT;                      /* begin: the tail is roughly 1  */
	} //end-if

	  /* compute more terms if needed */
	bin_tail = term;
	for (i = k + 1; i <= n; i++) {
		/*
		As
		term_i = bincoef(n,i) * p^i * (1-p)^(n-i)
		and
		bincoef(n,i)/bincoef(n,i-1) = n-1+1 / i,
		then,
		term_i / term_i-1 = (n-i+1)/i * p/(1-p)
		and
		term_i = term_i-1 * (n-i+1)/i * p/(1-p).
		1/i is stored in a table as they are computed,
		because divisions are expensive.
		p/(1-p) is computed only once and stored in 'p_term'.
		*/
		bin_term = (double)(n - i + 1) * (i<TABSIZE ?
			(inv[i] != 0.0 ? inv[i] : (inv[i] = 1.0 / (double)i)) :
			1.0 / (double)i);

		mult_term = bin_term * p_term;
		term *= mult_term;
		bin_tail += term;

		if (bin_term<1.0) {
			/* When bin_term<1 then mult_term_j<mult_term_i for j>i.
			Then, the error on the binomial tail when truncated at
			the i term can be bounded by a geometric series of form
			term_i * sum mult_term_i^j.                            */
			err = term * ((1.0 - pow(mult_term, (double)(n - i + 1))) /
				(1.0 - mult_term) - 1.0);

			/* One wants an error at most of tolerance*final_result, or:
			tolerance * abs(-log10(bin_tail)-logNT).
			Now, the error that can be accepted on bin_tail is
			given by tolerance*final_result divided by the derivative
			of -log10(x) when x=bin_tail. that is:
			tolerance * abs(-log10(bin_tail)-logNT) / (1/bin_tail)
			Finally, we truncate the tail if the error is less than:
			tolerance * abs(-log10(bin_tail)-logNT) * bin_tail        */
			if (err < tolerance * fabs(-log10(bin_tail) - logNT) * bin_tail) break;
		} //end-if
	} //end-for

	return -log10(bin_tail) - logNT;
}
```



https://www.zhihu.com/question/539089644
![输入图片说明](https://foruda.gitee.com/images/1677907581924316657/9ba84132_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677917457965380737/6aa3b175_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677917434593587798/5eb2dd8c_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_42647783/article/details/81200534
![输入图片说明](https://foruda.gitee.com/images/1677917421840212526/8b1493d5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677917416393167566/3615eca8_8668676.png "屏幕截图")

这里其实已经把NFA说得很详细了
![输入图片说明](https://foruda.gitee.com/images/1677917529162904770/1329c314_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677917978907077189/c56d32f0_8668676.png "屏幕截图")

这里对NFA也说得非常细致。
https://blog.csdn.net/hola_tom/article/details/113816535
![输入图片说明](https://foruda.gitee.com/images/1677918960148674773/43ea4493_8668676.png "屏幕截图")
RTPL-VIO作者光流跟踪后用NFA，思想应该是把跟踪后的当做一个像LSD或者EDlines初步做好线段检测的，用NFA筛选一下。