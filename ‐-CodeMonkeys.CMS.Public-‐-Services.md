#### Overview

The **`MenuConfigurationService`** class in **CodeMonkeys CMS** is responsible for managing and updating the navigation menu's configuration. It allows controlling the menu entries and enabling or disabling the navigation menu while ensuring that changes are reflected across the application by triggering appropriate events.

---

### Key Features

#### **Menu Status Control**
The menu can be enabled or disabled using the **`IsEnabled`** property. Whenever this property changes, an internal notification is triggered to reflect the changes.

```csharp
private bool _isEnabled = true;
public bool IsEnabled
{
    get { return _isEnabled; }
    set
    {
        _isEnabled = value;
        DataUpdated();
    }
}
```

- **`IsEnabled`**: Determines whether the menu is enabled or disabled.
- **`DataUpdated()`**: This event is triggered whenever the **`IsEnabled`** status is changed, notifying other parts of the application about the change.

---

#### **Immutable Menu Entries**

The service maintains an **`ImmutableList`** of **`NavMenuEntry`** objects to ensure that no external code can modify the entries list directly without triggering notifications. This provides consistency and protects the integrity of the menu configuration.

```csharp
private ImmutableList<NavMenuEntry> _entries = new List<NavMenuEntry>().ToImmutableList();
public ImmutableList<NavMenuEntry> NavMenuEntries { get { return _entries; } }
```

- **`NavMenuEntries`**: This property exposes the menu entries in an immutable form, preventing direct modifications to the list.

---

#### **Priority-Based Entry Updates**

The service uses a priority system to determine which menu configuration takes precedence. Components with higher priority can replace the current menu entries.

```csharp
private int currentPriority = 0;

public void SetEntries(ImmutableList<NavMenuEntry> entries, int priority)
{
    if (priority > currentPriority)
    {
        _entries = entries;
        currentPriority = priority;
        DataUpdated();
    }
}
```

- **`currentPriority`**: This variable tracks the current priority level of the menu entries. Higher priority levels override lower ones.
- **`SetEntries`**: This method replaces the menu entries based on the provided priority level. If the new priority is higher than the current one, the menu entries are updated, and the **`DataUpdated()`** event is triggered.

---

### **DataUpdated Event**

The **`DataUpdated`** event is an action delegate that is invoked whenever the menu's configuration is updated, either through enabling/disabling the menu or replacing the menu entries. This allows other components to subscribe to the event and react accordingly.

```csharp
public event Action DataUpdated = delegate { };
```

- **`DataUpdated`**: This event notifies subscribers whenever there is a change in the menu configuration, such as changes in the enabled state or the menu entries.

---

### Conclusion

The **`MenuConfigurationService`** plays a crucial role in managing the dynamic navigation menu for the **CodeMonkeys CMS**. It ensures the integrity of the menu entries using immutable collections, provides a priority system to determine which configuration should be applied, and triggers notifications whenever changes occur, allowing seamless updates across the application.