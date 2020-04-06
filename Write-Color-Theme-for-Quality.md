Modders can create their own color theme for displaying colored text and colored frame around thing icon.  
One only needs to implement the [QualityColor](https://github.com/Mhburg/AwsomeInventory/blob/master/src/V1.1/Common/UI/QualityColor.cs) class.  
  
And don't forget to add the `[StaticConstructorOnStartup]` attribute to the class and Register the newly implementation to Awesome Inventory's service provider. For example,  
  
```cs
    [StaticConstructorOnStartup]
    public class QualityColorDefault : QualityColor
    {
        static QualityColorDefault()
        {
            Register(new QualityColorDefault());
        }
    }
```

A full example is as below,  
```cs
    /// <summary>
    /// Color Coded Mood Bar theme for quality color.
    /// </summary>
    [StaticConstructorOnStartup]
    public class QualityColorCCMB : QualityColor
    {
        static QualityColorCCMB()
        {
            Register(new QualityColorCCMB());
        }

        /// <inheritdoc/>
        public override Color Aweful => AwesomeInventoryTex.CCMB_Red;

        /// <inheritdoc/>
        public override Color Poor => AwesomeInventoryTex.CCMB_Orange;

        /// <inheritdoc/>
        public override Color Normal => AwesomeInventoryTex.CCMB_Yellow;

        /// <inheritdoc/>
        public override Color Good => AwesomeInventoryTex.CCMB_NeutralColor;

        /// <inheritdoc/>
        public override Color Excellent => AwesomeInventoryTex.CCMB_Cyan;

        /// <inheritdoc/>
        public override Color Masterwork => AwesomeInventoryTex.CCMB_HappyColor;

        /// <inheritdoc/>
        public override Color Legendary => ColorLibrary.BrightPurple;

        /// <inheritdoc/>
        public override Color Generic => Color.white;

        /// <inheritdoc/>
        public override int ID { get; } = AwesomeInventoryServiceProvider.GetNextAvailablePluginID();

        /// <inheritdoc/>
        public override string DisplayName => "Color Coded Mood Bar";
    }
```