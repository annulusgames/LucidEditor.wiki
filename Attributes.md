# Attributes
There are currently 31 types of attributes available.

## General

### ReadOnly

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [ReadOnly] public int foo;
    [ReadOnly] public int bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/ReadOnly.png" width="600">

### Button

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [Button]
    private void Foo()
    {
        Debug.Log("Foo!");
    }

    [Button(InspectorButtonSize.Large)]
    private void Bar()
    {
        Debug.Log("Bar!");
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/Button.png" width="600">

### PropertyOrder

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [PropertyOrder(1)] public int foo;
    [PropertyOrder(0)] public string bar;

    [PropertyOrder(-1), Button]
    private void Baz()
    {
        Debug.Log("Baz!");
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/PropertyOrder.png" width="600">

### ShowInInspector

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [SerializeField]
    private int _foo;

    [ShowInInspector] 
    public int foo => _foo;

    [ShowInInspector]
    public int GetFoo()
    {
        return _foo;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/ShowInInspector.png" width="600">

### OnValueChanged

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [OnValueChanged("OnValueChanged")] public int foo;

    private void OnValueChanged(int value)
    {
        Debug.Log(value);
    }
}
```

### HideMonoScript

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

[HideMonoScript]
public class AttributeExample : MonoBehaviour
{
    public int foo;
    public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HideMonoScript.png" width="600">

### DisableLucidEditor

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

[DisableLucidEditor]
public class AttributeExample : MonoBehaviour
{
    [SerializeReference] public IFoo foo;
    public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/DisableLucidEditor.png" width="600">

## Decorations

### Blockquote

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [Blockquote("Blockquote")]
    public int foo;
    public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/Blockquote.png" width="600">

### TitleHeader

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [TitleHeader("Title")]
    public int foo;
    public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/TitleHeader.png" width="600">

### SectionHeader

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [SectionHeader("Section")]
    public int foo;
    public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/SectionHeader.png" width="600">

### HorizontalLine

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [HorizontalLine]
    public int foo;
    [HorizontalLine(InspectorColor.Red)]
    public string bar;
    [HorizontalLine(1f, 0.5f, 0f)]
    public Vector3 baz;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HorizontalLine.png" width="600">

### GUIColor

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [GUIColor(InspectorColor.EditorWarning)] public int foo;
    [GUIColor(0.5f, 0.5f, 0f)] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/GUIColor.png" width="600">

### Indent

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [Indent] public int foo;
    [Indent(2)] public string bar;
    [Indent(3)] public Vector3 baz;
}
```
<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/Indent.png" width="600">

### HideLabel

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [HideLabel] public int foo;
    [HideLabel] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HideLabel.png" width="600">

### LabelText

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [LabelText("Hello")] public int foo;
    [LabelText("World")] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/LabelText.png" width="600">

### LabelWidth

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [LabelWidth(40f)] public int foo;
    [LabelWidth(200f)] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/LabelWidth.png" width="600">

### HelpBox

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [HelpBox("Info")] public int foo;
    [HelpBox("Error", HelpBoxMessageType.Error)] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HelpBox.png" width="600">

### HelpBoxIf

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [HelpBoxIf("IsNull", "obj is null.", HelpBoxMessageType.Error)] public GameObject obj;
    
    private bool IsNull()
    {
        return obj == null;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HelpBoxIf.png" width="600">

## Conditions

### ShowIf

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    public bool show;
    [ShowIf("show")] public GameObject obj;

    [ShowIf("AlwaysTrue")] public int foo;
    [ShowIf("AlwaysFalse")] public string bar;

    private bool AlwaysTrue => true;
    private bool AlwaysFalse()
    {
        return false;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/ShowIf.png" width="600">

### HideIf

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    public bool hide;
    [HideIf("hide")] public GameObject obj;

    [HideIf("AlwaysTrue")] public int foo;
    [HideIf("AlwaysFalse")] public string bar;

    private bool AlwaysTrue => true;
    private bool AlwaysFalse()
    {
        return false;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HideIf.png" width="600">

### EnableIf

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    public bool active;
    [EnableIf("active")] public GameObject obj;

    [EnableIf("AlwaysTrue")] public int foo;
    [EnableIf("AlwaysFalse")] public string bar;

    private bool AlwaysTrue => true;
    private bool AlwaysFalse()
    {
        return false;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/EnableIf.png" width="600">

### DisableIf

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    public bool inactive;
    [DisableIf("inactive")] public GameObject obj;

    [DisableIf("AlwaysTrue")] public int foo;
    [DisableIf("AlwaysFalse")] public string bar;

    private bool AlwaysTrue => true;
    private bool AlwaysFalse()
    {
        return false;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/DisableIf.png" width="600">

### DisableInPlayMode

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [DisableInPlayMode] public int foo;
    [DisableInPlayMode] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/DisableInPlayMode.png" width="600">

### DisableInEditMode

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [DisableInEditMode] public int foo;
    [DisableInEditMode] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/DisableInEditMode.png" width="600">

## Validation

### Required

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [Required]
    public GameObject obj;
    
    [Required("Custom Message")]
    public Transform tr;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/Required.png" width="600">

### ValidateInput

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [ValidateInput("IsNotNull")]
    public GameObject obj;

    [ValidateInput("IsZeroOrGreater", "foo must be 0 or greater.")]
    public int foo = -1;

    private bool IsNotNull(GameObject go)
    {
        return go != null;
    }

    private bool IsZeroOrGreater(int a)
    {
        return a >= 0;
    }
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/ValidateInput.png" width="600">

## Groups

### Group

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [Group("GroupName")] public int foo;
    [Group("GroupName")] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/Group.png" width="600">

### BoxGroup

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [BoxGroup("Box")] public int foo;
    [BoxGroup("Box")] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/BoxGroup.png" width="600">

### FoldoutGroup

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [FoldoutGroup("Foldout")] public int foo;
    [FoldoutGroup("Foldout")] public string bar;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/FoldoutGroup.png" width="600">

### TabGroup

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [TabGroup("Tab", "Tab A")] public int foo;
    [TabGroup("Tab", "Tab B")] public string bar;
    [TabGroup("Tab", "Tab C")] public Vector3 baz;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/TabGroup.png" width="600">

### HorizontalGroup

```cs
using UnityEngine;
using AnnulusGames.LucidTools.Inspector;

public class AttributeExample : MonoBehaviour
{
    [HorizontalGroup("Horizontal")] public int foo;
    [HorizontalGroup("Horizontal")] public int bar;
    [HorizontalGroup("Horizontal")] public int baz;
}
```

<img src="https://github.com/AnnulusGames/LucidEditor/blob/main/Assets/LucidEditor/Documentation~/Attributes/HorizontalGroup.png" width="600">
