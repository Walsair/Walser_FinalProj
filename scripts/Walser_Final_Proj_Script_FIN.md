# Final_Proj_Script_FIN


## Introduction:

This project uses forest structure data I collected in 2026 from 40
plots (30 × 30 m) in the Pinaleño Mountains, Arizona, for the habitat
analysis of the Mount Graham red squirrel. Twenty plots are paired
Turkey Flat plots: 10 occupied midden plots (used, MG) and 10 paired
control plots (available, MGC). The other 20 are random plots on West
Peak (WP), a possible translocation/reintroduction area. The raw data
are five spreadsheets: plot information, trees, ground cover,
densiometer readings and downed logs.

The goal is to turn the raw field sheets into one plot-level table and
test which forest features differ between used and available plots. The
tasks are:

1.  Load packages and the five raw data files.
2.  Tidy the raw tables (column names, plot groups, species codes, live
    trees, basal area).
3.  Summarize each data sheet to one row per plot.
4.  Join the summaries into one table.
5.  Pair each midden with its control and look at relationships between
    covariates.
6.  Fit a paired model for each covariate and record the results.
7.  Screen the covariates and keep those that differ between used and
    available plots.
8.  Plot the retained covariates.

The weeks of class content used in each chunk are listed in the comments
and in the README.

``` r
# seperate into different code chunks for each number.
# 1. Packages
library(tidyverse)
```

    Warning: package 'tidyverse' was built under R version 4.5.3

    Warning: package 'ggplot2' was built under R version 4.5.3

    Warning: package 'tidyr' was built under R version 4.5.3

    Warning: package 'readr' was built under R version 4.5.3

    Warning: package 'dplyr' was built under R version 4.5.3

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.0     ✔ stringr   1.5.1
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.0
    ✔ lubridate 1.9.4     ✔ tidyr     1.3.2
    ✔ purrr     1.1.0     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(vegan)
```

    Warning: package 'vegan' was built under R version 4.5.3

    Loading required package: permute

    Warning: package 'permute' was built under R version 4.5.3

``` r
library(survival)
```

The next chunk reads in the five raw data files using relative file
paths.

``` r
# 2. Load in Data
# Weeks 3 & 6
plots  <- read_csv("../data/raw/Plot.csv")
```

    Rows: 40 Columns: 9
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr  (2): plot_id, personnel
    dbl  (6): slope_percent, aspect, ndvi, elevation, utm_x, utm_y
    date (1): date

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
trees  <- read_csv("../data/raw/Tree_Data.csv")
```

    New names:
    Rows: 1533 Columns: 9
    ── Column specification
    ──────────────────────────────────────────────────────── Delimiter: "," chr
    (2): plot_id, tree_sp dbl (5): tree_num, tree_class, dbh, tree_height,
    canopy_height lgl (1): ...9 date (1): date
    ℹ Use `spec()` to retrieve the full column specification for this data. ℹ
    Specify the column types or set `show_col_types = FALSE` to quiet this message.
    • `` -> `...9`

``` r
ground <- read_csv("../data/raw/Ground_Comp_Data.csv")
```

    New names:
    Rows: 200 Columns: 14
    ── Column specification
    ──────────────────────────────────────────────────────── Delimiter: "," chr
    (2): plot_id, point dbl (8): litter_depth, duff_depth, moss_herb_veg,
    duff_litter, rocks, woody... lgl (3): ...12, ...13, ...14 date (1): date
    ℹ Use `spec()` to retrieve the full column specification for this data. ℹ
    Specify the column types or set `show_col_types = FALSE` to quiet this message.
    • `` -> `...11`
    • `` -> `...12`
    • `` -> `...13`
    • `` -> `...14`

``` r
dens   <- read_csv("../data/raw/Densiometer_Data.csv")
```

    Rows: 160 Columns: 12
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr  (2): plot_id, point_direction
    dbl  (9): center, N_7.5, N_15, E_7.5, E_15, S_7.5, S_15, W_7.5, W_15
    date (1): date

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
logs   <- read_csv("../data/raw/Log_Data.csv")
```

    Rows: 388 Columns: 7
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr  (2): plot_id, log_sp
    dbl  (4): log_class, length, large_dia, small_dia
    date (1): date

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

The next chunk tidies the raw tables: it removes extra spaces from
column names, adds a plot group from the plot ID, fixes species
spellings, marks live trees and calculates the basal area of each tree.

``` r
# 3. Tidy the Data
# Weeks 3, 6, & 7
#3a remove extra spaces from column names
ground <- ground |>
  rename_with(str_trim)

# Weeks 3 & 7
#3b group from plot_id prefix
plots <- plots |>
  mutate(group = str_remove(plot_id, "[0-9]+"))

# Weeks 2 & 7
#3c fix species spelling and mark live trees
trees <- trees |>
  mutate(tree_sp = toupper(str_remove_all(tree_sp, " ")),
         tree_sp = if_else(tree_sp == "A.JUNIPER" | tree_sp == "A.JUN", "AJUN", tree_sp),
         tree_sp = if_else(tree_sp == "G.OAK", "OAK", tree_sp),
         live = tree_class == 0)

logs <- logs |>
  mutate(log_sp = toupper(log_sp))
# Weeks 2 and 3
#3d basal area (m2) of each tree
trees <- trees |>
  mutate(ba_m2 = pi * (dbh / 200)^2)
```

The next chunk summarizes each data sheet to one row per plot and
converts counts and totals to per hectare values (each plot is 0.09 ha).

``` r
# 4. Summarize Each Data Sheet to One Row per Plot
# Each plot is 30 x 30 m = 0.09 ha.

# Weeks 2, 3, and 4
#4a live trees

tree_plot <- trees |>
  filter(live) |>
  group_by(plot_id) |>
  summarize(live_stems = n(),
            stems_ha = n() / 0.09,
            lba_m2ha = sum(ba_m2) / 0.09,
            qmd_cm = sqrt(mean(dbh^2)),
            lorey_ht_m = sum(tree_height * ba_m2) / sum(ba_m2),
            sd_ht_m = sd(tree_height),
            small_live_ha = sum(dbh < 20) / 0.09,
            medium_live_ha = sum(dbh >= 20 & dbh < 40) / 0.09,
            sdi = (n() / 0.09) * (sqrt(mean(dbh^2)) / 25.4)^1.605,
            .groups = "drop")

#4b all trees (live + dead): basal area, snags, large trees
dead_plot <- trees |>
  group_by(plot_id) |>
  summarize(total_ba_m2ha  = sum(ba_m2) / 0.09,
            live_ba_ratio  = sum(ba_m2[live]) / sum(ba_m2),
            snags_ha       = sum(!live) / 0.09,
            large_snags_ha = sum(!live & dbh >= 40) / 0.09,
            large_live_ha  = sum(live & dbh >= 40) / 0.09,
            .groups = "drop")

#4c ground cover: mean of the 5 quadrats per plot
ground_plot <- ground |>
  group_by(plot_id) |>
  summarize(litter_depth = mean(litter_depth, na.rm = TRUE),
            duff_depth = mean(duff_depth, na.rm = TRUE),
            moss_herb_veg = mean(moss_herb_veg),
            duff_litter = mean(duff_litter),
            rocks = mean(rocks),
            woody_debris = mean(woody_debris),
            bare_soil = mean(bare_soil),
            .groups = "drop")

# Weeks 3, 4, and 6

#4d densiometer canopy cover (1.47 x sum of 4 readings, averaged over 9 points)
canopy_plot <- dens |>
  pivot_longer(center:W_15, names_to = "station", values_to = "count") |>
  group_by(plot_id, station) |>
  summarize(station_pct = 1.47 * sum(count), .groups = "drop") |>
  group_by(plot_id) |>
  summarize(canopy_pct = mean(station_pct), .groups = "drop")

# Weeks 2, 3, and 4
#4e logs: number and volume per plot (Smalian's formula)
log_plot <- logs |>
  mutate(vol_m3 = length * (pi * (large_dia / 200)^2 + pi * (small_dia / 200)^2) / 2) |>
  group_by(plot_id) |>
  summarize(n_logs = n(),
            log_vol_m3ha = sum(vol_m3) / 0.09,
            decayed_log_vol_m3ha = sum(vol_m3[log_class >= 4]) / 0.09,
            .groups = "drop")

# Weeks 2 and 4
#4f species composition of live trees (spruce-fir basal area)
spp_plot <- trees |>
  filter(live) |>
  group_by(plot_id) |>
  summarize(primary_lba   = sum(ba_m2[tree_sp == "PIEN" | tree_sp == "PSME" | tree_sp == "ABCO"]) / 0.09,
            .groups = "drop")

# Weeks 2, 4, and 6
#4g tree species diversity of live trees
spp_counts <- trees |>
  filter(live) |>
  count(plot_id, tree_sp) |>
  pivot_wider(names_from = tree_sp, values_from = n, values_fill = 0)
comm <- as.matrix(spp_counts[, -1])

div_plot <- data.frame(plot_id = spp_counts$plot_id,
                       shannon = diversity(comm, "shannon"),
                       simpson = diversity(comm, "simpson"))
div_plot$evenness <- div_plot$shannon / log(rowSums(comm > 0))
```

The next chunk joins the plot summaries into one table, sets missing log
values to zero (plots with no logs) and saves the combined table to the
processed data folder.

``` r
#Weeks 3, 4, and 6
# 5. Join Everything Into One Table
plot_data_537 <- plots |>
  left_join(tree_plot, by = "plot_id") |>
  left_join(dead_plot, by = "plot_id") |>
  left_join(ground_plot, by = "plot_id") |>
  left_join(canopy_plot, by = "plot_id") |>
  left_join(log_plot, by = "plot_id") |>
  left_join(spp_plot, by = "plot_id") |>
  left_join(div_plot, by = "plot_id") |>
  mutate(n_logs = replace_na(n_logs, 0),
         log_vol_m3ha = replace_na(log_vol_m3ha, 0),
         decayed_log_vol_m3ha = replace_na(decayed_log_vol_m3ha, 0))

write_csv(plot_data_537, "../data/processed/plot_data_537_combined_537.csv")
```

The next chunk keeps only the Turkey Flat plots, codes middens as used
(1) and controls as available (0), links each midden with its own
control, and plots live basal area for each plot group.

``` r
# 6. Paired Data: Each Midden With Its Own Control

# Weeks 2 and 3
#6a Mt Graham plots only; y = 1 midden (used), 0 control (available)
all_data_537 <- as.data.frame(plot_data_537[plot_data_537$group == "MG" | plot_data_537$group == "MGC", ])
all_data_537$y <- ifelse(all_data_537$group == "MG", 1, 0)
table(all_data_537$y)
```

     0  1 
    10 10 

``` r
# Weeks 2 and 4
#6b which control goes with which midden (same id = a pair)
pair_key <- data.frame(
  plot_id = c("MG02", "MGC02", "MG03", "MGC03", "MG05", "MGC05", "MG04", "MGC04",
              "MG06", "MGC06", "MG08", "MGC01", "MG10", "MGC10", "MG09", "MGC09",
              "MG07", "MGC08", "MG01", "MGC07"),
  id      = rep(1:10, each = 2))

paired <- merge(all_data_537, pair_key, by = "plot_id")
table(paired$id, paired$y)
```

        
         0 1
      1  1 1
      2  1 1
      3  1 1
      4  1 1
      5  1 1
      6  1 1
      7  1 1
      8  1 1
      9  1 1
      10 1 1

``` r
# Weeks 5 and 6
#6c boxplot of live basal area
lba_fig_537 <- ggplot(plot_data_537, aes(x = group, y = lba_m2ha, fill = group)) +
  geom_boxplot() +
  labs(x = "Group", y = "Live basal area (m2/ha)", fill = "Group") +
  theme_bw()
lba_fig_537
```

![](Walser_Final_Proj_Script_FIN_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
ggsave("../figures/lba_fig_537.png", plot = lba_fig_537)
```

    Saving 7 x 5 in image

The next chunk looks at relationships between covariates across all 40
plots: canopy cover against live basal area, and total basal area
against Lorey’s height.

``` r
#7. Relationships Between Covariates

# Week 5
#7a canopy cover vs live basal area
cc_lba <- ggplot(plot_data_537, aes(x = lba_m2ha, y = canopy_pct)) +
  geom_point(aes(color = group), size = 3) +
  geom_smooth(method = "lm", color = "black") +
  labs(x = "Live basal area (m2/ha)", y = "Canopy cover (%)", color = "Group") +
  theme_bw()
cc_lba
```

    `geom_smooth()` using formula = 'y ~ x'

![](Walser_Final_Proj_Script_FIN_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
canopy_lm <- lm(canopy_pct ~ lba_m2ha, data = plot_data_537)
summary(canopy_lm)
```

    Call:
    lm(formula = canopy_pct ~ lba_m2ha, data = plot_data_537)

    Residuals:
         Min       1Q   Median       3Q      Max 
    -21.9279  -9.3659  -0.7512   9.9141  23.6015 

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept)  43.0603     5.6998   7.555 4.42e-09 ***
    lba_m2ha      0.5757     0.1406   4.093 0.000214 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 11.94 on 38 degrees of freedom
    Multiple R-squared:  0.306, Adjusted R-squared:  0.2878 
    F-statistic: 16.76 on 1 and 38 DF,  p-value: 0.0002138

``` r
#7b Total basal area vs Lorey's Height
lmh_tba_537 <- ggplot(plot_data_537, aes(x = lorey_ht_m, y = total_ba_m2ha)) +
  geom_point(aes(color = group), size = 3) +
  geom_smooth(method = "lm", color = "black") +
  labs(x = "Lorey's Height (m)", y = "Total Basal Area (m2/ha)", color = "Group") +
  theme_bw()

ggsave("../figures/lmh_tba_537.png", plot = lmh_tba_537)
```

    Saving 7 x 5 in image
    `geom_smooth()` using formula = 'y ~ x'

The next chunk fits a paired (conditional) logistic regression for each
of the 30 covariates, comparing each midden only with its own control. I
wrote a function to calculate AICc, which corrects AIC for small samples
(10 pairs, one covariate per model). A for loop fits each model and
stores its slope, likelihood-ratio test and AICc in one table.

``` r
# 8. Paired Models (Conditional Logistic Regression)

# Week 11
#8a function to calculate AICc for a clogit model (n = 10 pairs, K = 1 covariate)
aicc_clogit <- function(model, n = 10, K = 1) {
  AIC(model) + (2 * K * (K + 1)) / (n - K - 1)
}

# Week 2
#8b covariates to test
covars <- c("elevation", "slope_percent", "ndvi", "stems_ha", "lba_m2ha",
            "qmd_cm", "lorey_ht_m", "sd_ht_m", "small_live_ha", "medium_live_ha",
            "large_live_ha", "sdi", "total_ba_m2ha", "live_ba_ratio", "snags_ha",
            "large_snags_ha", "canopy_pct", "n_logs", "log_vol_m3ha", "decayed_log_vol_m3ha",
            "litter_depth", "duff_depth", "moss_herb_veg", "duff_litter", "rocks",
            "woody_debris", "bare_soil", "shannon", "simpson", "evenness")

clogit_results_537 <- data.frame(covariate = covars,
                                 slope     = NA,
                                 lrt_chisq = NA,
                                 lrt_p     = NA,
                                 aicc      = NA)

# Week 13
#8c for loop: fit one paired model per covariate and save the results
for (i in seq_along(covars)) {
  f <- reformulate(c(covars[i], "strata(id)"), response = "y")
  m <- clogit(f, data = paired)
  s <- summary(m)
  clogit_results_537$slope[i]     <- coef(m)
  clogit_results_537$lrt_chisq[i] <- s$logtest["test"]
  clogit_results_537$lrt_p[i]     <- s$logtest["pvalue"]
  clogit_results_537$aicc[i]      <- aicc_clogit(m)
}

# Week 3
#8d sort by p-value
clogit_results_537 <- clogit_results_537 |>
  arrange(lrt_p)
clogit_results_537
```

                  covariate         slope    lrt_chisq      lrt_p     aicc
    1          log_vol_m3ha  2.574994e-02 6.357872e+00 0.01168616 10.00507
    2               shannon  6.426163e+00 5.940369e+00 0.01479792 10.42257
    3             bare_soil -1.291598e-01 4.709067e+00 0.03000393 11.65388
    4                   sdi  9.561027e-03 4.609526e+00 0.03179482 11.75342
    5               simpson  8.597913e+00 4.359769e+00 0.03679729 12.00317
    6              stems_ha  1.181996e-02 4.330155e+00 0.03744284 12.03279
    7                n_logs  3.142703e-01 4.225112e+00 0.03982998 12.13783
    8            lorey_ht_m  4.210195e-01 4.194386e+00 0.04055803 12.16856
    9         small_live_ha  1.134402e-02 3.712683e+00 0.05400054 12.65026
    10              sd_ht_m  8.282560e-01 3.678600e+00 0.05511510 12.68434
    11           canopy_pct  9.199547e-02 3.645143e+00 0.05623298 12.71780
    12             lba_m2ha  9.605278e-02 3.291524e+00 0.06963838 13.07142
    13       medium_live_ha  3.101534e-02 2.880597e+00 0.08965276 13.48235
    14        moss_herb_veg -1.269043e-01 2.489756e+00 0.11458948 13.87319
    15         woody_debris  6.981974e-02 2.335628e+00 0.12644400 14.02732
    16           duff_depth  4.275135e-01 1.824297e+00 0.17680265 14.53865
    17         litter_depth  7.102550e-01 1.548915e+00 0.21329572 14.81403
    18        live_ba_ratio  6.650088e+00 1.320402e+00 0.25051999 15.04254
    19            elevation  3.213655e-02 1.315208e+00 0.25145381 15.04774
    20        large_live_ha -1.634964e-02 1.284822e+00 0.25700441 15.07812
    21        total_ba_m2ha  3.534782e-02 1.278706e+00 0.25813982 15.08424
    22             snags_ha  1.386804e-02 1.246452e+00 0.26423128 15.11649
    23             evenness  3.679002e+00 1.131424e+00 0.28747181 13.84523
    24          duff_litter  3.194660e-02 9.085021e-01 0.34051218 15.45444
    25 decayed_log_vol_m3ha  1.193709e-02 6.096938e-01 0.43490313 15.75325
    26                 ndvi  2.865888e+00 4.864769e-02 0.82543332 16.31430
    27                rocks  5.410076e-03 1.513875e-02 0.90207572 16.34780
    28        slope_percent -5.691188e-03 1.507468e-02 0.90228211 16.34787
    29               qmd_cm  3.181646e-03 2.054402e-03 0.96384785 16.36089
    30       large_snags_ha -7.769591e-18 1.776357e-15 0.99999997 16.36294

The next chunk screens the covariates. Because the sample is small (10
pairs), covariates with a likelihood-ratio p \< 0.08 are retained. An
if/else statement inside a for loop labels each covariate as retained or
dropped, and the results are saved.

``` r
# 9. Screen Covariates

# Weeks 12 and 13
#9a if/else statement inside a for loop: retained (p < 0.08) or dropped
clogit_results_537$screen <- NA

for (i in seq_len(nrow(clogit_results_537))) {
  if (clogit_results_537$lrt_p[i] < 0.08) {
    clogit_results_537$screen[i] <- "Retained"
  } else {
    clogit_results_537$screen[i] <- "Dropped"
  }
}

table(clogit_results_537$screen)
```

     Dropped Retained 
          18       12 

``` r
# Weeks 2 and 3
#9b direction of each effect and save the table
clogit_results_537 <- clogit_results_537 |>
  mutate(direction = if_else(slope > 0, "Higher at used", "Lower at used"))

write_csv(clogit_results_537, "../data/processed/clogit_results_537.csv")
```

The last chunk plots the retained covariates. The data are reshaped to
long format so each covariate gets its own panel, comparing used and
available plots.

``` r
# 10. Plot the Retained Covariates

# Weeks 3 and 6
#10a retained covariates in long format
sig_537 <- clogit_results_537$covariate[clogit_results_537$screen == "Retained"]

sig_long_537 <- paired |>
  select(id, y, all_of(sig_537)) |>
  pivot_longer(all_of(sig_537), names_to = "covariate", values_to = "value") |>
  mutate(group = factor(if_else(y == 1, "Used", "Available"), levels = c("Used", "Available")))
sig_537
```

     [1] "log_vol_m3ha"  "shannon"       "bare_soil"     "sdi"          
     [5] "simpson"       "stems_ha"      "n_logs"        "lorey_ht_m"   
     [9] "small_live_ha" "sd_ht_m"       "canopy_pct"    "lba_m2ha"     

``` r
# Week 5
#10b boxplots of used vs available plots for each retained covariate
sig_fig_537 <- ggplot(sig_long_537, aes(x = group, y = value, fill = group)) +
  geom_boxplot(outlier.shape = NA, width = 0.5) +
  geom_jitter(width = 0.08, size = 1.5) +
  scale_fill_manual(values = c(Used = "grey70", Available = "white"), guide = "none") +
  facet_wrap(~ covariate, scales = "free_y", ncol = 4) +
  labs(x = NULL, y = NULL) +
  theme_classic()

sig_fig_537
```

![](Walser_Final_Proj_Script_FIN_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
ggsave("../figures/boxplots_sig_537.png", plot = sig_fig_537, width = 12, height = 9)
```
