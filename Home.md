## Welcome to the M4nuskomponents wiki!

The M4nuskomponents are a bunch of tweaked controls and components.

The usable components themselves are in the ClassLibrary section. You can add a reference to the .dll or library in your project and all the components will then show up in the >M4nuskomponents section of the Toolbox.

The solution also include a demo application to show/test each of them.

### Logger
Textbox rigged to allow direct use as logger. 

Internal string builder, automatic count/date/time stamping of line with ToString format editable in designer.
Once created simply call .AddLine to ... add a line of text in it. 

The Count stamps can be reset anytime or be kept when clearing the logger by using the .Clear(bool) method.

### ImageControl
PictureBox with built-in controls to be used with "usual" UX mouse controls for zooming and panning inside image.

Click-Drag to pan, MouseWheel to zoom in/out.

A few controls are also available programaticaly such as the pan positon, zoom level and an ImageAttributes to modify externally how the system renders the picture.

### ControlFlasher
Component for simple UI feedback. 

Call the component with default (designer-time) or on-the-fly values to flash/fade the background color of any Control-class component.

Useful to give feedback on the result of a button-click or if some TextBox is not filled.
```
private void ColorSelectButton_Click(object sender, EventArgs e)
{
    if (colorDialog1.ShowDialog() == DialogResult.OK)
    {
        controlFlasher1.Flash(ColorSelectButton, Color.GreenYellow, 350);
		theColor = colorDialog1.Color;
    }
    else
    {
        controlFlasher1.Flash(ColorSelectButton, Color.Red, 550);
    }
}
```
		