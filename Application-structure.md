## Basic components
- Model
- View <-- (model)
  - GUI <-- (handlers)
  - Handlers <-- (view, model)
- AppCommands (set of static functions, Object class)
```
model = AppModel()
view = AppView(model)
view.mainloop()
```
## Methods of each component
[Application interface](Application-interface), [View interface](Application-interface)

