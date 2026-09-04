library(tidyverse)
library(agricolae)

# Import data
dat <- read.csv("gray_leaf_spot_severity.csv", check.names = FALSE)

# Clean spaces
names(dat) <- trimws(names(dat))

dat <- dat %>%
  mutate(across(where(is.character), trimws))

# Keep inoculated plants
inoc <- dat %>%
  filter(Treatment == "Inoculated") %>%
  mutate(
    PlantCultivar = paste(Plants, Cultivar, sep = " - ")
  )

# Desired order: cool-season first, then warm-season
plant_order <- c(
  "tall fescue - Spyder",
  "tall fescue - Titanium",
  "bluegrass - Blue Devil",
  "hard fescue - Bighorn GT",
  "perennial ryegrass - Siletz",
  "creeping red fescue - Boreal",
  "creeping bentgrass - Tyee",
  "St. Augustinegrass - Raleigh",
  "seashore paspalum - Sealect",
  "bermudagrass - Tiftuf",
  "zoysiagrass - El Toro"
)

# Set plotting order
inoc$PlantCultivar <- factor(
  inoc$PlantCultivar,
  levels = plant_order
)

# Calculate AUDPC
days <- c(14, 21, 29)

inoc$AUDPC <- apply(
  inoc[, c("DPI14", "DPI21", "DPI29")],
  1,
  function(x) agricolae::audpc(
    x,
    days,
    type = "absolute"
  )
)

# One-way ANOVA
anova_model <- aov(
  AUDPC ~ PlantCultivar,
  data = inoc
)

summary(anova_model)

# Check assumptions
shapiro.test(residuals(anova_model))
bartlett.test(AUDPC ~ PlantCultivar, data = inoc)

# Tukey HSD
TukeyHSD(anova_model)

# Tukey grouping letters
HSD <- HSD.test(
  anova_model,
  "PlantCultivar",
  group = TRUE
)

HSD$groups

# Prepare letters for plot
letters <- HSD$groups %>%
  rownames_to_column("PlantCultivar") %>%
  select(PlantCultivar, groups) %>%
  left_join(
    inoc %>%
      group_by(PlantCultivar) %>%
      summarise(
        y = max(AUDPC) + 8,
        .groups = "drop"
      ),
    by = "PlantCultivar"
  )

# Give letters the same order
letters$PlantCultivar <- factor(
  letters$PlantCultivar,
  levels = plant_order
)

# Make plot
p <- ggplot(inoc, aes(x = PlantCultivar, y = AUDPC)) +
  geom_boxplot() +
  geom_jitter(width = 0.1) +
  geom_vline(
    xintercept = 7.5,
    linetype = "dashed"
  ) +
  geom_text(
    data = letters,
    aes(
      x = PlantCultivar,
      y = y,
      label = groups
    ),
    inherit.aes = FALSE,
    size = 5
  ) +
  theme_classic() +
  theme(
    axis.text.x = element_text(
      angle = 45,
      hjust = 1
    )
  ) +
  labs(
    x = "Plant - Cultivar",
    y = "Area under disease progress curve (AUDPC)"
  )

p

ggsave(
  "AUDPC_boxplot.tiff",
  plot = p,
  width = 10,
  height = 7,
  units = "in",
  dpi = 600,
  compression = "lzw"
)

ggsave(
  "AUDPC_boxplot.pdf",
  plot = p,
  width = 10,
  height = 7,
  units = "in"
)

R.version.string
