
*italics*
**bold**
`background highlight`

Let me write some formlas, e.g. $x^2$ or $$x^2$$ and that's it.


```
The *raw* text **is** like **_this_**. $\frac{x^2}{n-1}$
```

The *raw* text **is** like **_this_**. $\frac{x^2}{n-1}$


|Text|Effect|
|:---|:---:|
|`# First-level Header`|# First-level Header|
|`## Second-level Header`|## Second-level Header|
|`### Third-level Header`|### Third-level Header|
|`#### Fourth-level Header`|#### Fourth-level Header|
|`##### Fifth-level Header`|##### Fifth-level Header|
|`###### Sixth-level Header`|###### Sixth-level Header|
|`####### Seventh-level Header`|Just regular text!|
|`_italic_`|_italic_|
|`*italic*`|*italic*|
|`__bold__`|__bold__|
|`**bold**`|**bold**|
|`X~i~`|X~i~|
|`$X_i$`|$X_i$|
|`X^2^`|X^2^|
|`X~i~^2^`|X~i~^2^|
|`X^2^~i~`|X^2^~i~|
|`[RStudio](https://www.rstudio.com)`|[RStudio](https://www.rstudio.com)|
|`<span style="font-variant:small-caps;">Small Caps</span>`|<span style="font-variant:small-caps;">Small Caps</span>|
|`![Image Name](path/to/image)`||
|`^[This is a footnote]`|^[This is a footnote]|
| | |


If you do not want a certain heading to be numbered, add `{-}` after the heading. 
```
# Non-numbered Header {-}
```

Unordered list starts with any one of `-`, `+`, or `*`. They are all the same; just pick whichever one you like. You can nest one list within another list by indenting the sub-list with either (a) four spaces or (b) hitting the `tab` key to create the equivalent of four spaces (e.g., by default, one `tab` yields two spaces and hence you will need to hit the `tab` key twice). Unordered list works with only three levels, after which it will just repeat using the symbol intended for the third level. 

- item1
- item2
    - item2.1
    - item2.2
        - item2.2.1
        - item2.2.2
            - item2.2.2.1
            - item2.2.2.2
                - item2.2.2.2.1
                - item2.2.2.2.2

+ item1
+ item2
    + item2.1
    + item2.2
        + item2.2.1
        + item2.2.2
            + item2.2.2.1
            + item2.2.2.2
                + item2.2.2.2.1
                + item2.2.2.2.2


* item1
* item2
    * item2.1
    * item2.2
        * item2.2.1
        * item2.2.2
            * item2.2.2.1
            * item2.2.2.2
                * item2.2.2.2.1
                * item2.2.2.2.2





Check out options for knitr: <https://yihui.name/knitr/options/>

Writing math formulas in markdown: <http://csrgxtu.github.io/2015/03/20/Writing-Mathematic-Fomulars-in-Markdown/>

## Including Plots

You can also embed plots, for example:

```{r pressure, echo=FALSE}
plot(pressure)
```

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.



$$ab, a b, a    b, a~b, a~~b, a~~~b$$

|Code|Effect|
|-|-|
|`**bold text**`|**This is bold text**||
|`* italicized*`|*This text is italicized*||
|`~~mistaken text~~`|~~This was mistaken text~~||
|`**This text is _extremely_ important**`|**This text is _extremely_ important**||
|`[GitHub Pages](https://pages.github.com/).`|This site was built using [GitHub Pages](https://pages.github.com/)||
|`rename \*our-new-project\* to \*our-old-project\*.`|Let's rename \*our-new-project\* to \*our-old-project\*||

## Mathematic Fomulars
### Greek Letters
|Code|Effect|
|-|-|
|`$\alpha$`|$\alpha$|
|`$A$`|$A$||
|`$\beta$`|$\beta|$|
|`$B$`|$B$||
|`$\gammma$`|$\gamma$||
|`$\Gamma$`|$\Gamma$||
|`$\pi$`|$\pi$||
|`$\Pi$`|$\Pi$||
|`$\phi$`|$\phi$||
|`$\varphi$`|$\varphi$||

### Operators
|Code|Effect|
|-|-|
|`$\cos$`|$\cos$||
|`$\sin$`|$\sin$||
|`$\lim$`|$\lim$||
|`$\exp$`|$\exp$||
|`$\infty$`|$\infty$||
|`$\bmod$`|$\bmod$||
|`$\times$`|$\times$||
|`$\to$`|$\to$||


### algebraic expression
|Code|Effect|
|-|-|
|`$k_{n+1}$`|$k_{n+1}$||
|`$n^24$`|$n^2$||
|`$k_n^2$`|$k_n^2$||
|`$\sqrt{k}$`|$\sqrt{k}$||
|`$\sqrt[n]{k}$`|$\sqrt[n]{k}$||
|`$\sum_{i=1}^{10} t_i$`|$\sum_{i=1}^{10} t_i$||
|`$^3/_7$`|$^3/_7$||	
|`$\sum_{i=1}^{10} t_i$`|$\sum_{i=1}^{10} t_i$||
|`$\int\limits_a^b$`|$\int\limits_a^b$||
|`$\int y \mathrm{d}x$`|$\int y \mathrm{d}x$||
|`$\overrightarrow{AB}$`|$\overrightarrow{AB}$||
