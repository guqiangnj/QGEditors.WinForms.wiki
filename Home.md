Welcome to the QGEditors.WinForms wiki!

**ButtonEditControl**

![](http://images2015.cnblogs.com/blog/498627/201612/498627-20161224235501776-817858731.png)

Example:

下面的代码创建一个 ButtonEditControl 实例，并将其放在一个名为 panel1 的 Panel 中。同时向 ButtonEditControl 实例中添加两个靠右顺序排列的按钮，第一个按钮使用默认的按钮类型（省略号），另一个按钮则改为 (ButtonPredefines.Delete) 。
代码执行的结果显示如下︰

![](http://images2015.cnblogs.com/blog/498627/201612/498627-20161223073702464-756757865.png)

`ButtonEditControl btnEdit1 = new ButtonEditControl();

btnEdit1.Buttons.Add(new EditorButton());
btnEdit1.Buttons.Add(new EditorButton(ButtonPredefines.Delete));
panel1.Controls.Add(btnEdit1);`

ButtonPredefines 预置的按钮类型。

> > > kjl

* AT	             ![](http://images2015.cnblogs.com/blog/498627/201612/498627-20161225003341979-2016690142.png)
* Attachment	
* Backward	
* Delete	
* Edit	
* Elipsis	
* Favorite	
* File	
* Forward	
* Help	
* Left	
* Lock 	
* Loop 	
* Mail 	
* Minus 	
* OK 	
* Option 	
* Pause 	
* Play 	
* Plus 	
* Redo 	
* Right 	
* Save 	
* Search	
* Trash 	
* Undo 	
* Unlock 	
* Up 	