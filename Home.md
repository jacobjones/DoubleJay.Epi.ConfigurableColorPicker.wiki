The Configurable Color Picker provides an easy-to-use color picker for Episerver—which allows full configurability of the color palette.

![Configurable Color Picker](https://raw.githubusercontent.com/jacobjones/DoubleJay.Epi.ConfigurableColorPicker/master/images/configurable-color-picker.png)

## Version 2 Breaking Changes

Version 2 added the ability to name palettes and use these throughout the website, as such, configuration and usage changed significantly. Please consult with [[the version 2 documentation|Usage-(Version-2)]] for full details.

**Important**: If upgrading from Color Picker v1 then there are several important breaking changes you should be aware of:

1. You no longer need to use UIHint or BackingType attributes. You should now only decorate the property using the ColorPickerAttribute (`DoubleJay.Epi.ConfigurableColorPicker.Infrastructure`).

   Your property should now look like this:

   ```cs
   [ColorPicker]
   public virtual IColor Color { get; set; }
   ```

   More details are available in the [[Usage|Usage-(Version-2)#Usage]] section of the documentation.

2. If using multi-tenant functionality (i.e. a different palette per host) then please be aware that the config structure has changed. Please refer to the [[Configuring the Palette Based on the Site|Usage-(Version-2)#configuring-the-palette-based-on-the-site]] section in the documentation for details.

3. Automatic fallbacks are no longer required and the config structure has also been revised. Consequently, config changes will be necessary if using fallbacks.

   Again, this is covered in the documentation—please see [[Assigning a Fallback Palette|Usage-(Version-2)#assigning-a-fallback-palette]].