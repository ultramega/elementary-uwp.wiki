# Translating Elementary

Translating this app is simply a matter of creating two files, Resources.resw and Elements.resw, and changing the values into your language. The values to change are the contents of the `value` tags within `data` tags. These files must be placed in the `Elementary/Strings/xx` directory where _xx_ is the language code.

Github users can fork the repository, add their translated files, and then create a pull request. If you are not a Github user, you can simply email your translations to elementary@ultramegasoft.com. Be sure to include how you'd like to be credited in your pull request or email.

## Store Description

Here is the English version of the store description. Create a translated version and place it in `store/[lang]/store.txt`.

```
[title]
Elementary: Periodic Table

[keywords]
Science
Chemistry
Elements
Periodic Table

[short-description]
Open-source Periodic Table of the Elements and element reference app.

[description]
Elementary is a simple Periodic Table and element reference application.

Features:
- Zoomable Periodic Table of the Elements
- Tap an element to view some basic details
- Easy access to Wikipedia and a YouTube video on the element
- Free with absolutely no ads!

Videos provided by Periodic Videos (http://www.periodicvideos.com/)

Licensed under The MIT License
Source available at: https://github.com/ultramega/elementary-uwp

Twitter: https://twitter.com/ultramegasoft
Facebook: https://www.facebook.com/ultramegasoft
Google+: https://plus.google.com/+UltraMegaSoftware
```

## Files

Here's the English version of the resource files with all translatable items included.

### Elementary/Strings/en-US/Resources.resw
```xml
<?xml version="1.0" encoding="utf-8"?>
<root>
  <!-- ... -->
  <data name="About.License.Text" xml:space="preserve">
    <value>License</value>
  </data>
  <data name="About.Sources.Text" xml:space="preserve">
    <value>Sources</value>
  </data>
  <data name="About.Support.Text" xml:space="preserve">
    <value>Support</value>
  </data>
  <data name="About.Version.Text" xml:space="preserve">
    <value>Version</value>
  </data>
  <data name="About.Website.Text" xml:space="preserve">
    <value>Website</value>
  </data>
  <data name="AppDescription" xml:space="preserve">
    <value>Open-source Periodic Table of the Elements and element reference app.</value>
  </data>
  <data name="AppName" xml:space="preserve">
    <value>Elementary: Periodic Table</value>
  </data>
  <data name="Button.Sort.Content" xml:space="preserve">
    <value>Sort</value>
  </data>
  <data name="Button.Video.ToolTipService.ToolTip" xml:space="preserve">
    <value>Watch video</value>
  </data>
  <data name="Button.Wiki.ToolTipService.ToolTip" xml:space="preserve">
    <value>Wikipedia</value>
  </data>
  <data name="Dialog.About.Title" xml:space="preserve">
    <value>About Elementary</value>
  </data>
  <data name="Dialog.About.PrimaryButtonText" xml:space="preserve">
    <value>Close</value>
  </data>
  <data name="Dialog.Details.PrimaryButtonText" xml:space="preserve">
    <value>Close</value>
  </data>
  <data name="Input.Filter.PlaceholderText" xml:space="preserve">
    <value>Filter by name or symbol</value>
  </data>
  <data name="Label.Abundance.Text" xml:space="preserve">
    <value>Abundance</value>
  </data>
  <data name="Label.BlockColors.Text" xml:space="preserve">
    <value>Color by</value>
  </data>
  <data name="Label.Boil.Text" xml:space="preserve">
    <value>Boiling point</value>
  </data>
  <data name="Label.Category.Text" xml:space="preserve">
    <value>Category</value>
  </data>
  <data name="Label.Configuration.Text" xml:space="preserve">
    <value>Electron configuration</value>
  </data>
  <data name="Label.Density.Text" xml:space="preserve">
    <value>Density</value>
  </data>
  <data name="Label.Electrons.Text" xml:space="preserve">
    <value>Electrons per shell</value>
  </data>
  <data name="Label.GPB.Text" xml:space="preserve">
    <value>Group, period, block</value>
  </data>
  <data name="Label.Heat.Text" xml:space="preserve">
    <value>Specific heat</value>
  </data>
  <data name="Label.Isotopes.Text" xml:space="preserve">
    <value>Common isotopes</value>
  </data>
  <data name="Label.Melt.Text" xml:space="preserve">
    <value>Melting point</value>
  </data>
  <data name="Label.Name.Text" xml:space="preserve">
    <value>Name</value>
  </data>
  <data name="Label.Negativity.Text" xml:space="preserve">
    <value>Electronegativity</value>
  </data>
  <data name="Label.Number.Text" xml:space="preserve">
    <value>Atomic number</value>
  </data>
  <data name="Label.SubtextValue.Text" xml:space="preserve">
    <value>Display</value>
  </data>
  <data name="Label.Symbol.Text" xml:space="preserve">
    <value>Symbol</value>
  </data>
  <data name="Label.Weight.Text" xml:space="preserve">
    <value>Atomic weight</value>
  </data>
  <data name="Menu.About.Label" xml:space="preserve">
    <value>About</value>
  </data>
  <data name="Menu.ListView.Label" xml:space="preserve">
    <value>List view</value>
  </data>
  <data name="Menu.Settings.Label" xml:space="preserve">
    <value>Settings</value>
  </data>
  <data name="Settings.DarkTheme.Button.Text" xml:space="preserve">
    <value>Dark theme</value>
  </data>
  <data name="Settings.ElementColors.Block.Content" xml:space="preserve">
    <value>Block</value>
  </data>
  <data name="Settings.ElementColors.Category.Content" xml:space="preserve">
    <value>Category</value>
  </data>
  <data name="Settings.ElementColors.Description.Text" xml:space="preserve">
    <value>Property to use to color the elements</value>
  </data>
  <data name="Settings.ElementColors.Header.Text" xml:space="preserve">
    <value>Element colors</value>
  </data>
  <data name="Settings.ShowControls.Description.Content" xml:space="preserve">
    <value>Show the controls for the Periodic Table in the table view</value>
  </data>
  <data name="Settings.ShowControls.Header.Text" xml:space="preserve">
    <value>Periodic Table controls</value>
  </data>
  <data name="Settings.SubtextValue.Description.Text" xml:space="preserve">
    <value>The value to display under the element symbol</value>
  </data>
  <data name="Settings.SubtextValue.Header.Text" xml:space="preserve">
    <value>Block value</value>
  </data>
  <data name="Settings.TemperatureUnits.Description.Text" xml:space="preserve">
    <value>Units used to display temperature values</value>
  </data>
  <data name="Settings.TemperatureUnits.Header.Text" xml:space="preserve">
    <value>Temperature units</value>
  </data>
  <data name="Sort.Name.Text" xml:space="preserve">
    <value>Element name</value>
  </data>
  <data name="Sort.Number.Text" xml:space="preserve">
    <value>Atomic number</value>
  </data>
  <data name="SubtextValues" xml:space="preserve">
    <value>Atomic weight;Density (g/cm³);Melting point (K);Boiling point (K);Specific heat (J/g·K);Electronegativity (Pauling);Abundance (mg/kg)</value>
  </data>
  <data name="Title.ElementDetails" xml:space="preserve">
    <value>Element details for {0}</value>
  </data>
  <data name="Title.ElementList" xml:space="preserve">
    <value>List of elements</value>
  </data>
  <data name="Title.PeriodicTable.Text" xml:space="preserve">
    <value>Periodic Table of the Elements</value>
  </data>
  <data name="Title.Settings.Text" xml:space="preserve">
    <value>Elementary settings</value>
  </data>
  <data name="Title.Sort.Text" xml:space="preserve">
    <value>Sort by</value>
  </data>
  <data name="Unknown" xml:space="preserve">
    <value>unknown</value>
  </data>
</root>
```

###  Elementary/Strings/en-US/Elements.resw
```xml
﻿<?xml version="1.0" encoding="utf-8"?>
<root>
  <!-- ... -->
  <!--
    Names of the element categories separated by semicolons.
  -->
  <data name="Categories" xml:space="preserve">
    <value>Non-metal;Noble gas;Alkali metal;Alkaline earth metal;Metalloid;Halogen;Metal;Transition metal;Lanthanide;Actinide</value>
  </data>
  <!--
    List of element names identified by their atomic number.
  -->
  <data name="Name.001" xml:space="preserve">
    <value>Hydrogen</value>
  </data>
  <data name="Name.002" xml:space="preserve">
    <value>Helium</value>
  </data>
  <data name="Name.003" xml:space="preserve">
    <value>Lithium</value>
  </data>
  <data name="Name.004" xml:space="preserve">
    <value>Beryllium</value>
  </data>
  <data name="Name.005" xml:space="preserve">
    <value>Boron</value>
  </data>
  <data name="Name.006" xml:space="preserve">
    <value>Carbon</value>
  </data>
  <data name="Name.007" xml:space="preserve">
    <value>Nitrogen</value>
  </data>
  <data name="Name.008" xml:space="preserve">
    <value>Oxygen</value>
  </data>
  <data name="Name.009" xml:space="preserve">
    <value>Fluorine</value>
  </data>
  <data name="Name.010" xml:space="preserve">
    <value>Neon</value>
  </data>
  <data name="Name.011" xml:space="preserve">
    <value>Sodium</value>
  </data>
  <data name="Name.012" xml:space="preserve">
    <value>Magnesium</value>
  </data>
  <data name="Name.013" xml:space="preserve">
    <value>Aluminium</value>
  </data>
  <data name="Name.014" xml:space="preserve">
    <value>Silicon</value>
  </data>
  <data name="Name.015" xml:space="preserve">
    <value>Phosphorus</value>
  </data>
  <data name="Name.016" xml:space="preserve">
    <value>Sulphur</value>
  </data>
  <data name="Name.017" xml:space="preserve">
    <value>Chlorine</value>
  </data>
  <data name="Name.018" xml:space="preserve">
    <value>Argon</value>
  </data>
  <data name="Name.019" xml:space="preserve">
    <value>Potassium</value>
  </data>
  <data name="Name.020" xml:space="preserve">
    <value>Calcium</value>
  </data>
  <data name="Name.021" xml:space="preserve">
    <value>Scandium</value>
  </data>
  <data name="Name.022" xml:space="preserve">
    <value>Titanium</value>
  </data>
  <data name="Name.023" xml:space="preserve">
    <value>Vanadium</value>
  </data>
  <data name="Name.024" xml:space="preserve">
    <value>Chromium</value>
  </data>
  <data name="Name.025" xml:space="preserve">
    <value>Manganese</value>
  </data>
  <data name="Name.026" xml:space="preserve">
    <value>Iron</value>
  </data>
  <data name="Name.027" xml:space="preserve">
    <value>Cobalt</value>
  </data>
  <data name="Name.028" xml:space="preserve">
    <value>Nickel</value>
  </data>
  <data name="Name.029" xml:space="preserve">
    <value>Copper</value>
  </data>
  <data name="Name.030" xml:space="preserve">
    <value>Zinc</value>
  </data>
  <data name="Name.031" xml:space="preserve">
    <value>Gallium</value>
  </data>
  <data name="Name.032" xml:space="preserve">
    <value>Germanium</value>
  </data>
  <data name="Name.033" xml:space="preserve">
    <value>Arsenic</value>
  </data>
  <data name="Name.034" xml:space="preserve">
    <value>Selenium</value>
  </data>
  <data name="Name.035" xml:space="preserve">
    <value>Bromine</value>
  </data>
  <data name="Name.036" xml:space="preserve">
    <value>Krypton</value>
  </data>
  <data name="Name.037" xml:space="preserve">
    <value>Rubidium</value>
  </data>
  <data name="Name.038" xml:space="preserve">
    <value>Strontium</value>
  </data>
  <data name="Name.039" xml:space="preserve">
    <value>Yttrium</value>
  </data>
  <data name="Name.040" xml:space="preserve">
    <value>Zirconium</value>
  </data>
  <data name="Name.041" xml:space="preserve">
    <value>Niobium</value>
  </data>
  <data name="Name.042" xml:space="preserve">
    <value>Molybdenum</value>
  </data>
  <data name="Name.043" xml:space="preserve">
    <value>Technetium</value>
  </data>
  <data name="Name.044" xml:space="preserve">
    <value>Ruthenium</value>
  </data>
  <data name="Name.045" xml:space="preserve">
    <value>Rhodium</value>
  </data>
  <data name="Name.046" xml:space="preserve">
    <value>Palladium</value>
  </data>
  <data name="Name.047" xml:space="preserve">
    <value>Silver</value>
  </data>
  <data name="Name.048" xml:space="preserve">
    <value>Cadmium</value>
  </data>
  <data name="Name.049" xml:space="preserve">
    <value>Indium</value>
  </data>
  <data name="Name.050" xml:space="preserve">
    <value>Tin</value>
  </data>
  <data name="Name.051" xml:space="preserve">
    <value>Antimony</value>
  </data>
  <data name="Name.052" xml:space="preserve">
    <value>Tellurium</value>
  </data>
  <data name="Name.053" xml:space="preserve">
    <value>Iodine</value>
  </data>
  <data name="Name.054" xml:space="preserve">
    <value>Xenon</value>
  </data>
  <data name="Name.055" xml:space="preserve">
    <value>Caesium</value>
  </data>
  <data name="Name.056" xml:space="preserve">
    <value>Barium</value>
  </data>
  <data name="Name.057" xml:space="preserve">
    <value>Lanthanum</value>
  </data>
  <data name="Name.058" xml:space="preserve">
    <value>Cerium</value>
  </data>
  <data name="Name.059" xml:space="preserve">
    <value>Praseodymium</value>
  </data>
  <data name="Name.060" xml:space="preserve">
    <value>Neodymium</value>
  </data>
  <data name="Name.061" xml:space="preserve">
    <value>Promethium</value>
  </data>
  <data name="Name.062" xml:space="preserve">
    <value>Samarium</value>
  </data>
  <data name="Name.063" xml:space="preserve">
    <value>Europium</value>
  </data>
  <data name="Name.064" xml:space="preserve">
    <value>Gadolinium</value>
  </data>
  <data name="Name.065" xml:space="preserve">
    <value>Terbium</value>
  </data>
  <data name="Name.066" xml:space="preserve">
    <value>Dysprosium</value>
  </data>
  <data name="Name.067" xml:space="preserve">
    <value>Holmium</value>
  </data>
  <data name="Name.068" xml:space="preserve">
    <value>Erbium</value>
  </data>
  <data name="Name.069" xml:space="preserve">
    <value>Thulium</value>
  </data>
  <data name="Name.070" xml:space="preserve">
    <value>Ytterbium</value>
  </data>
  <data name="Name.071" xml:space="preserve">
    <value>Lutetium</value>
  </data>
  <data name="Name.072" xml:space="preserve">
    <value>Hafnium</value>
  </data>
  <data name="Name.073" xml:space="preserve">
    <value>Tantalum</value>
  </data>
  <data name="Name.074" xml:space="preserve">
    <value>Tungsten</value>
  </data>
  <data name="Name.075" xml:space="preserve">
    <value>Rhenium</value>
  </data>
  <data name="Name.076" xml:space="preserve">
    <value>Osmium</value>
  </data>
  <data name="Name.077" xml:space="preserve">
    <value>Iridium</value>
  </data>
  <data name="Name.078" xml:space="preserve">
    <value>Platinum</value>
  </data>
  <data name="Name.079" xml:space="preserve">
    <value>Gold</value>
  </data>
  <data name="Name.080" xml:space="preserve">
    <value>Mercury</value>
  </data>
  <data name="Name.081" xml:space="preserve">
    <value>Thallium</value>
  </data>
  <data name="Name.082" xml:space="preserve">
    <value>Lead</value>
  </data>
  <data name="Name.083" xml:space="preserve">
    <value>Bismuth</value>
  </data>
  <data name="Name.084" xml:space="preserve">
    <value>Polonium</value>
  </data>
  <data name="Name.085" xml:space="preserve">
    <value>Astatine</value>
  </data>
  <data name="Name.086" xml:space="preserve">
    <value>Radon</value>
  </data>
  <data name="Name.087" xml:space="preserve">
    <value>Francium</value>
  </data>
  <data name="Name.088" xml:space="preserve">
    <value>Radium</value>
  </data>
  <data name="Name.089" xml:space="preserve">
    <value>Actinium</value>
  </data>
  <data name="Name.090" xml:space="preserve">
    <value>Thorium</value>
  </data>
  <data name="Name.091" xml:space="preserve">
    <value>Protactinium</value>
  </data>
  <data name="Name.092" xml:space="preserve">
    <value>Uranium</value>
  </data>
  <data name="Name.093" xml:space="preserve">
    <value>Neptunium</value>
  </data>
  <data name="Name.094" xml:space="preserve">
    <value>Plutonium</value>
  </data>
  <data name="Name.095" xml:space="preserve">
    <value>Americium</value>
  </data>
  <data name="Name.096" xml:space="preserve">
    <value>Curium</value>
  </data>
  <data name="Name.097" xml:space="preserve">
    <value>Berkelium</value>
  </data>
  <data name="Name.098" xml:space="preserve">
    <value>Californium</value>
  </data>
  <data name="Name.099" xml:space="preserve">
    <value>Einsteinium</value>
  </data>
  <data name="Name.100" xml:space="preserve">
    <value>Fermium</value>
  </data>
  <data name="Name.101" xml:space="preserve">
    <value>Mendelevium</value>
  </data>
  <data name="Name.102" xml:space="preserve">
    <value>Nobelium</value>
  </data>
  <data name="Name.103" xml:space="preserve">
    <value>Lawrencium</value>
  </data>
  <data name="Name.104" xml:space="preserve">
    <value>Rutherfordium</value>
  </data>
  <data name="Name.105" xml:space="preserve">
    <value>Dubnium</value>
  </data>
  <data name="Name.106" xml:space="preserve">
    <value>Seaborgium</value>
  </data>
  <data name="Name.107" xml:space="preserve">
    <value>Bohrium</value>
  </data>
  <data name="Name.108" xml:space="preserve">
    <value>Hassium</value>
  </data>
  <data name="Name.109" xml:space="preserve">
    <value>Meitnerium</value>
  </data>
  <data name="Name.110" xml:space="preserve">
    <value>Darmstadtium</value>
  </data>
  <data name="Name.111" xml:space="preserve">
    <value>Roentgenium</value>
  </data>
  <data name="Name.112" xml:space="preserve">
    <value>Copernicium</value>
  </data>
  <data name="Name.113" xml:space="preserve">
    <value>Ununtrium</value>
  </data>
  <data name="Name.114" xml:space="preserve">
    <value>Flerovium</value>
  </data>
  <data name="Name.115" xml:space="preserve">
    <value>Ununpentium</value>
  </data>
  <data name="Name.116" xml:space="preserve">
    <value>Livermorium</value>
  </data>
  <data name="Name.117" xml:space="preserve">
    <value>Ununseptium</value>
  </data>
  <data name="Name.118" xml:space="preserve">
    <value>Ununoctium</value>
  </data>
  <!--
    List of Wikipedia pages for each element identified by their atomic number.

    These are usually just the name of the element, but there may be exceptions in cases of
    ambiguity.
  -->
  <data name="Wiki.001" xml:space="preserve">
    <value>Hydrogen</value>
  </data>
  <data name="Wiki.002" xml:space="preserve">
    <value>Helium</value>
  </data>
  <data name="Wiki.003" xml:space="preserve">
    <value>Lithium</value>
  </data>
  <data name="Wiki.004" xml:space="preserve">
    <value>Beryllium</value>
  </data>
  <data name="Wiki.005" xml:space="preserve">
    <value>Boron</value>
  </data>
  <data name="Wiki.006" xml:space="preserve">
    <value>Carbon</value>
  </data>
  <data name="Wiki.007" xml:space="preserve">
    <value>Nitrogen</value>
  </data>
  <data name="Wiki.008" xml:space="preserve">
    <value>Oxygen</value>
  </data>
  <data name="Wiki.009" xml:space="preserve">
    <value>Fluorine</value>
  </data>
  <data name="Wiki.010" xml:space="preserve">
    <value>Neon</value>
  </data>
  <data name="Wiki.011" xml:space="preserve">
    <value>Sodium</value>
  </data>
  <data name="Wiki.012" xml:space="preserve">
    <value>Magnesium</value>
  </data>
  <data name="Wiki.013" xml:space="preserve">
    <value>Aluminium</value>
  </data>
  <data name="Wiki.014" xml:space="preserve">
    <value>Silicon</value>
  </data>
  <data name="Wiki.015" xml:space="preserve">
    <value>Phosphorus</value>
  </data>
  <data name="Wiki.016" xml:space="preserve">
    <value>Sulphur</value>
  </data>
  <data name="Wiki.017" xml:space="preserve">
    <value>Chlorine</value>
  </data>
  <data name="Wiki.018" xml:space="preserve">
    <value>Argon</value>
  </data>
  <data name="Wiki.019" xml:space="preserve">
    <value>Potassium</value>
  </data>
  <data name="Wiki.020" xml:space="preserve">
    <value>Calcium</value>
  </data>
  <data name="Wiki.021" xml:space="preserve">
    <value>Scandium</value>
  </data>
  <data name="Wiki.022" xml:space="preserve">
    <value>Titanium</value>
  </data>
  <data name="Wiki.023" xml:space="preserve">
    <value>Vanadium</value>
  </data>
  <data name="Wiki.024" xml:space="preserve">
    <value>Chromium</value>
  </data>
  <data name="Wiki.025" xml:space="preserve">
    <value>Manganese</value>
  </data>
  <data name="Wiki.026" xml:space="preserve">
    <value>Iron</value>
  </data>
  <data name="Wiki.027" xml:space="preserve">
    <value>Cobalt</value>
  </data>
  <data name="Wiki.028" xml:space="preserve">
    <value>Nickel</value>
  </data>
  <data name="Wiki.029" xml:space="preserve">
    <value>Copper</value>
  </data>
  <data name="Wiki.030" xml:space="preserve">
    <value>Zinc</value>
  </data>
  <data name="Wiki.031" xml:space="preserve">
    <value>Gallium</value>
  </data>
  <data name="Wiki.032" xml:space="preserve">
    <value>Germanium</value>
  </data>
  <data name="Wiki.033" xml:space="preserve">
    <value>Arsenic</value>
  </data>
  <data name="Wiki.034" xml:space="preserve">
    <value>Selenium</value>
  </data>
  <data name="Wiki.035" xml:space="preserve">
    <value>Bromine</value>
  </data>
  <data name="Wiki.036" xml:space="preserve">
    <value>Krypton</value>
  </data>
  <data name="Wiki.037" xml:space="preserve">
    <value>Rubidium</value>
  </data>
  <data name="Wiki.038" xml:space="preserve">
    <value>Strontium</value>
  </data>
  <data name="Wiki.039" xml:space="preserve">
    <value>Yttrium</value>
  </data>
  <data name="Wiki.040" xml:space="preserve">
    <value>Zirconium</value>
  </data>
  <data name="Wiki.041" xml:space="preserve">
    <value>Niobium</value>
  </data>
  <data name="Wiki.042" xml:space="preserve">
    <value>Molybdenum</value>
  </data>
  <data name="Wiki.043" xml:space="preserve">
    <value>Technetium</value>
  </data>
  <data name="Wiki.044" xml:space="preserve">
    <value>Ruthenium</value>
  </data>
  <data name="Wiki.045" xml:space="preserve">
    <value>Rhodium</value>
  </data>
  <data name="Wiki.046" xml:space="preserve">
    <value>Palladium</value>
  </data>
  <data name="Wiki.047" xml:space="preserve">
    <value>Silver</value>
  </data>
  <data name="Wiki.048" xml:space="preserve">
    <value>Cadmium</value>
  </data>
  <data name="Wiki.049" xml:space="preserve">
    <value>Indium</value>
  </data>
  <data name="Wiki.050" xml:space="preserve">
    <value>Tin</value>
  </data>
  <data name="Wiki.051" xml:space="preserve">
    <value>Antimony</value>
  </data>
  <data name="Wiki.052" xml:space="preserve">
    <value>Tellurium</value>
  </data>
  <data name="Wiki.053" xml:space="preserve">
    <value>Iodine</value>
  </data>
  <data name="Wiki.054" xml:space="preserve">
    <value>Xenon</value>
  </data>
  <data name="Wiki.055" xml:space="preserve">
    <value>Caesium</value>
  </data>
  <data name="Wiki.056" xml:space="preserve">
    <value>Barium</value>
  </data>
  <data name="Wiki.057" xml:space="preserve">
    <value>Lanthanum</value>
  </data>
  <data name="Wiki.058" xml:space="preserve">
    <value>Cerium</value>
  </data>
  <data name="Wiki.059" xml:space="preserve">
    <value>Praseodymium</value>
  </data>
  <data name="Wiki.060" xml:space="preserve">
    <value>Neodymium</value>
  </data>
  <data name="Wiki.061" xml:space="preserve">
    <value>Promethium</value>
  </data>
  <data name="Wiki.062" xml:space="preserve">
    <value>Samarium</value>
  </data>
  <data name="Wiki.063" xml:space="preserve">
    <value>Europium</value>
  </data>
  <data name="Wiki.064" xml:space="preserve">
    <value>Gadolinium</value>
  </data>
  <data name="Wiki.065" xml:space="preserve">
    <value>Terbium</value>
  </data>
  <data name="Wiki.066" xml:space="preserve">
    <value>Dysprosium</value>
  </data>
  <data name="Wiki.067" xml:space="preserve">
    <value>Holmium</value>
  </data>
  <data name="Wiki.068" xml:space="preserve">
    <value>Erbium</value>
  </data>
  <data name="Wiki.069" xml:space="preserve">
    <value>Thulium</value>
  </data>
  <data name="Wiki.070" xml:space="preserve">
    <value>Ytterbium</value>
  </data>
  <data name="Wiki.071" xml:space="preserve">
    <value>Lutetium</value>
  </data>
  <data name="Wiki.072" xml:space="preserve">
    <value>Hafnium</value>
  </data>
  <data name="Wiki.073" xml:space="preserve">
    <value>Tantalum</value>
  </data>
  <data name="Wiki.074" xml:space="preserve">
    <value>Tungsten</value>
  </data>
  <data name="Wiki.075" xml:space="preserve">
    <value>Rhenium</value>
  </data>
  <data name="Wiki.076" xml:space="preserve">
    <value>Osmium</value>
  </data>
  <data name="Wiki.077" xml:space="preserve">
    <value>Iridium</value>
  </data>
  <data name="Wiki.078" xml:space="preserve">
    <value>Platinum</value>
  </data>
  <data name="Wiki.079" xml:space="preserve">
    <value>Gold</value>
  </data>
  <data name="Wiki.080" xml:space="preserve">
    <value>Mercury_(element)</value>
  </data>
  <data name="Wiki.081" xml:space="preserve">
    <value>Thallium</value>
  </data>
  <data name="Wiki.082" xml:space="preserve">
    <value>Lead</value>
  </data>
  <data name="Wiki.083" xml:space="preserve">
    <value>Bismuth</value>
  </data>
  <data name="Wiki.084" xml:space="preserve">
    <value>Polonium</value>
  </data>
  <data name="Wiki.085" xml:space="preserve">
    <value>Astatine</value>
  </data>
  <data name="Wiki.086" xml:space="preserve">
    <value>Radon</value>
  </data>
  <data name="Wiki.087" xml:space="preserve">
    <value>Francium</value>
  </data>
  <data name="Wiki.088" xml:space="preserve">
    <value>Radium</value>
  </data>
  <data name="Wiki.089" xml:space="preserve">
    <value>Actinium</value>
  </data>
  <data name="Wiki.090" xml:space="preserve">
    <value>Thorium</value>
  </data>
  <data name="Wiki.091" xml:space="preserve">
    <value>Protactinium</value>
  </data>
  <data name="Wiki.092" xml:space="preserve">
    <value>Uranium</value>
  </data>
  <data name="Wiki.093" xml:space="preserve">
    <value>Neptunium</value>
  </data>
  <data name="Wiki.094" xml:space="preserve">
    <value>Plutonium</value>
  </data>
  <data name="Wiki.095" xml:space="preserve">
    <value>Americium</value>
  </data>
  <data name="Wiki.096" xml:space="preserve">
    <value>Curium</value>
  </data>
  <data name="Wiki.097" xml:space="preserve">
    <value>Berkelium</value>
  </data>
  <data name="Wiki.098" xml:space="preserve">
    <value>Californium</value>
  </data>
  <data name="Wiki.099" xml:space="preserve">
    <value>Einsteinium</value>
  </data>
  <data name="Wiki.100" xml:space="preserve">
    <value>Fermium</value>
  </data>
  <data name="Wiki.101" xml:space="preserve">
    <value>Mendelevium</value>
  </data>
  <data name="Wiki.102" xml:space="preserve">
    <value>Nobelium</value>
  </data>
  <data name="Wiki.103" xml:space="preserve">
    <value>Lawrencium</value>
  </data>
  <data name="Wiki.104" xml:space="preserve">
    <value>Rutherfordium</value>
  </data>
  <data name="Wiki.105" xml:space="preserve">
    <value>Dubnium</value>
  </data>
  <data name="Wiki.106" xml:space="preserve">
    <value>Seaborgium</value>
  </data>
  <data name="Wiki.107" xml:space="preserve">
    <value>Bohrium</value>
  </data>
  <data name="Wiki.108" xml:space="preserve">
    <value>Hassium</value>
  </data>
  <data name="Wiki.109" xml:space="preserve">
    <value>Meitnerium</value>
  </data>
  <data name="Wiki.110" xml:space="preserve">
    <value>Darmstadtium</value>
  </data>
  <data name="Wiki.111" xml:space="preserve">
    <value>Roentgenium</value>
  </data>
  <data name="Wiki.112" xml:space="preserve">
    <value>Copernicium</value>
  </data>
  <data name="Wiki.113" xml:space="preserve">
    <value>Ununtrium</value>
  </data>
  <data name="Wiki.114" xml:space="preserve">
    <value>Flerovium</value>
  </data>
  <data name="Wiki.115" xml:space="preserve">
    <value>Ununpentium</value>
  </data>
  <data name="Wiki.116" xml:space="preserve">
    <value>Livermorium</value>
  </data>
  <data name="Wiki.117" xml:space="preserve">
    <value>Ununseptium</value>
  </data>
  <data name="Wiki.118" xml:space="preserve">
    <value>Ununoctium</value>
  </data>
  <!--
    The language code subdomain of Wikipedia.
  -->
  <data name="Wiki.Language" xml:space="preserve">
    <value>en</value>
  </data>
</root>
```