Adaptive Card Extensions (ACEs) are a new SharePoint Framework component type, which enable
developers to build rich, native extensions to Viva Connections' Dashboards and SharePoint
Pages. Since Adaptive Card Extensions use Microsoft's Adaptive Card Framework to generate UI
with its declarative JSON schema, you only need to focus on your component's business logic
and let SPFx handle making your component look good and work across all platforms.

## 1 - Scaffold an Adaptive Card Extension project

Install the SPFx generator.

```Shell
npm install -g @microsoft/generator-sharepoint
```

Run the generator with the `--plusbeta` option.

```Shell
yo @microsoft/sharepoint --plusbeta
```

Scaffold your solution as you would like, but ensure you select `Adaptive Card Extension`
when asked which component type to create.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-yo.png?raw=true)

> **NOTE**: Ensure `Y` is entered for *"Do you want to allow tenant admin the choice of being
> able to deploy the solution to all sites immediately without running any feature deployment
> or adding apps in sites?"*. This setting is needed for a future lab.

> The generator will prompt you for the template (Basic Card, Image, or Primary Text) used by the Card. Select "Primary Text Template" for this lab.

After the dependencies are installed and your project is scaffolded we are ready to continue
with Lab \#1.

## 2 - Serve the ACE in the Workbench

Before digging into the code, run the scaffolded output and see what an Adaptive
Card Extension looks like. The inner development loop with ACEs is very similar to SPFx
Web Parts. We can serve locally and run the code on the workbench.

> __NOTE__: If you have never used SPFx or this is a new environment, run `gulp trust-dev-cert` before running the next step. A developer certificate needs to be installed to trust serving the code from localhost.

```Shell
gulp serve -l --nobrowser
```

- `-l`, skips tests and `tslint` to make the inner loop faster
- `--nobrowser`, skips trying to launch the `localhost` test page

Once the code is being served, navigate to the hosted Workbench.

> https://{tenant}.sharepoint.com/_layouts/15/workbench.aspx

Open the Toolbox and select your ACE.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-toolbox.png?raw=true)

### 2.1 - Card View

ACEs can render in two distinct ways. The first way an ACE can render is called the `Card view`.
When rendered on a Dashboard or a Page, ACEs will always start in this view.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-hw-ace.png?raw=true)

### 2.2 - Quick View

The second way an ACE can render is called the `Quick view`. When interacted with, ACEs can
launch a larger, customized experience.
> **Note**: ACE interaction is disabled while in Edit mode. The Workbench or Page must be in
`Preview` or `Read` mode to interact with the ACE.

Switch the Workbench to Preview mode.
![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-preview.png?raw=true)

Click on the `Quick View` button on the ACE.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-hw-ql.png?raw=true)

## 3 - Examine the scaffolded code

### 3.1 - Base class

> Navigate to `src/adaptiveCardExtensions/helloWorld/HelloWorldAdaptiveCardExtension.ts`.

```typescript
export default class HelloWorldAdaptiveCardExtension extends BaseAdaptiveCardExtension<
  IHelloWorldAdaptiveCardExtensionProps,
  IHelloWorldAdaptiveCardExtensionState
> {
  // ...
}
```

All ACEs must extend from the `BaseAdaptiveCardExtension` class. There are two optional generics,
which can be defined.

1. `TProperties` - Similar to Web Parts, this is
the set of persisted properties of the component (*property bag*).
2. `TState` -  Unique to ACEs and can *optionally* define the set of
renderable data.

### 3.2 - Render

```typescript
protected renderCard(): string | undefined {
  return CARD_VIEW_REGISTRY_ID;
}

```

`renderCard` is a `virtual` method, which returns a string identifier to a
registered View; more on View registration later. This method is invoked during the **initial**
render of the Card view. If `renderCard` is not overriden,
then a default Card view will be rendered.

> Comment out `renderCard` and see what happens.

```typescript
/*
protected renderCard(): string | undefined {
  return CARD_VIEW_REGISTRY_ID;
}
*/
```

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-default.png?raw=true)

> Uncomment out `renderCard`.

The default Card view, will render using the following properties from the manifest:

- Icon - `iconImageUrl`
- Title - `title`
- Card text - `description`

> **Note**: Unlike with the Card view, there is no default Quick view.

### 3.2.1 - View registration
For a View to be used it must be registered with its respective `ViewNavigator`.

```typescript
declare class ViewNavigator<TView extends IAdaptiveCardExtensionView> {
  /**
   * Registers a new view.
   *
   * @remarks `initializer` must return an instance of a {@link BaseView}.
   *
   * @remarks `initializer` is not called until `id` is pushed onto the view stack.
   *
   * @remarks A View with a given `id` is only initialized once, and the instance is reused if it is pushed more than once
   *
   * @param id - Unique identifier for the view.
   * @param initializer - Function that returns a new view, which is only called if no view with the `id` already exists.
   */
  register(id: string, initializer: () => TView): void;
}
```

```typescript
this.cardNavigator.register(CARD_VIEW_REGISTRY_ID, () => new CardView());
this.quickViewNavigator.register(QUICK_VIEW_REGISTRY_ID, () => new QuickView());
```

> **Note**: Registration must be done before a View is used. This could be done in the constructor or `onInit`.

### 3.2.2 - Card Views

> Navigate to `src/adaptiveCardExtensions/helloWorld/cardView/CardView.ts`.

Card views must extend from these base classes:

- `BaseBasicCardView`

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-basic-ace.png?raw=true)

- `BaseImageCardView`

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-image-ace.png?raw=true)

- `BasePrimaryTextCardView`

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-primary-ace.png?raw=true)

Each of these Views will render differently and have different constraints on what data can be provided
to the template.

> **Note**: Card views' Adaptive Card template are fixed and cannot be changed.

Additionally there two generics for the `properties` and `state` objects shared between the view and the ACE.

1. `TProperties` - The View's properties interface, the same interface used by persisted properties of the ACE (*property bag*).
2. `TState` - The View's generic state interface, which must be the same as the ACE's state interface

> **Note**: SPFx will automatically propagate changes to the ACE's state to each View.

The `data` getter is the only method which must be implemented by a Card view. The return type is
unique to the parent class of the View.

`cardButtons` determines how many buttons appear on the Card and what action to perform when clicked.
If `cardButtons` is not implemented then no buttons will appear on the Card.

> **Note**: Whereas the initial Card view is specified in the ACE's `renderCard` method, the initial Quick view is specified as part of a button's action `parameters`. This allows two buttons to potentially open different views.

> Add a second button.

```typescript
public get cardButtons(): [ICardButton] | [ICardButton, ICardButton] | undefined {
  return [
    {
      title: strings.QuickViewButton,
      action: {
        type: 'QuickView',
        parameters: {
          view: QUICK_VIEW_REGISTRY_ID
        }
      }
    },
    {
      title: 'Bing',
      action: {
        type: 'ExternalLink',
        parameters: {
          target: 'https://www.bing.com'
        }
      }
    }
  ];
}
```

Initially, there won't be any change in the Card. This is because the `Medium` Card size for
`BasePrimaryTextCardView` only shows one button. SPFx will select the first element in the tuple.

> Change the Card size by going to the Property Pane and selecting `Large`.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-size.png?raw=true)

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-large.png?raw=true)

Clicking on the "Bing" button will open Bing in a new tab.

`onCardSelection` determines what will happen if the Card is clicked. If `onCardSelection` is not
implemented then nothing will happen when the Card is clicked.
> Change the Card selection to open the Quick view.

```typescript
public get onCardSelection(): IQuickViewCardAction | IExternalLinkCardAction | undefined {
  return {
    type: 'QuickView',
    parameters: {
      view: QUICK_VIEW_REGISTRY_ID
    }
  };
}
```
Clicking on the Card will now open the Quick view.

### 3.2.3 - Quick Views

> Navigate to `src/adaptiveCardExtensions/helloWorld/quickView/QuickView.ts`.

Quick views must extend from `BaseAdaptiveCardView`. There are two optional generics, which can be
defined.

1. `TData` - The type returned from the `data` getter method.
2. `TProperties` - Similar to the Quick view, this is the same interface used by persisted properties of the ACE (*property bag*).
3. `TState` - Similar to the Card view, this is the set of stateful data the View needs to render.
`TState` must share properties with the ACE's state interface.

A Quick View has more control over the Adaptive Card template schema than a Card view. The
`template` getter must return valid Adaptive Card template JSON. SPFx ACEs support Adaptive Card
templating. The properties on the object returned from the `data` getter will automatically be mapped
to the bound template slot.

For example, `${description}` is bound to `this.state.description`.

```typescript
public get data(): IQuickViewData {
  return {
    // ...
    description: this.state.description
  };
}
```

```typescript
{
  type: 'TextBlock',
  text: '${description}',
  wrap: true
}
```

> **Note**: You must use the updated Adaptive Card binding syntax which uses `$` and brackets.

Remove the `description` property from the Quick view data, and add two buttons.

> Update `IQuickViewData`

```typescript
export interface IQuickViewData {
  title: string;
  subTitle: string;
}
```

> Update `data`.

```typescript
public get data(): IQuickViewData {
  return {
    subTitle: this.state.subTitle,
    title: strings.Title
  };
}
```

> Navigate to `src/adaptiveCardExtensions/helloWorld/HelloWorldAdaptiveCardExtension.ts`

Update `IHelloWorldAdaptiveCardExtensionState`, `onInit`, and `onPropertyPaneFieldChanged`

```typescript
export interface IHelloWorldAdaptiveCardExtensionState {
  subTitle: string;
}
```

```typescript
public onInit(): Promise<void> {
  this.state = {
    subTitle: 'No button clicked'
  };
  // ...
}
```

```typescript
protected onPropertyPaneFieldChanged(propertyPath: string, oldValue: any, newValue: any): void {

}
```

Remove the reference to `this.state.description` from the Card view

> Navigate to `src/adaptiveCardExtensions/helloWorld/cardView/CardView.ts`.

```typescript
public get data(): IPrimaryTextCardParameters {
  return {
    primaryText: strings.PrimaryText,
    description: this.properties.description
  };
}
```

> **Note:** In its `template` getter, the Quick view of the ACE you generated returns the object from a JSON file.

> Update `src/adaptiveCardExtensions/helloWorld/quickView/template/QuickViewTemplate.json`.

```json
{
  "schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "type": "AdaptiveCard",
  "version": "1.2",
  "body": [
    {
      "type": "TextBlock",
      "weight": "Bolder",
      "text": "${title}"
    },
    {
      "type": "TextBlock",
      "text": "${subTitle}",
      "wrap": true
    },
    {
      "type": "ActionSet",
      "actions": [
        {
          "type": "Action.Submit",
          "title": "Button One",
          "style": "positive",
          "data": {
            "id": "button1",
            "message": "Clicked Button One"
          }
        },
        {
          "type": "Action.Submit",
          "title": "Button Two",
          "data": {
            "id": "button2",
            "message": "Clicked Button Two"
          }
        }
      ]
    }
  ]
}
```

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-new-ql.png?raw=true)

### 3.3 - Action handlers

Actions are handled by the views in which they are defined.

The Quick view has two buttons, but the view is currently not handling the `Submit`
action. The `onAction` method is invoked whenever an Adaptive Card Action is executed, e.g. `Action.Submit`.

> In `QuickView.ts`, override `onAction` to handle the two button clicks.

```typescript
import { ISPFxAdaptiveCard, BaseAdaptiveCardView, IActionArguments } from '@microsoft/sp-adaptive-card-extension-base';
```

```typescript
public onAction(action: IActionArguments): void {
  if (action.type === 'Submit') {
    const { id, message } = action.data;
    switch (id) {
      case 'button1':
      case 'button2':
        this.setState({
          subTitle: message
        })
        break;
    }
  }
}
```

Clicking on either button will now set the state's `subTitle` to the `data.message` value, causing a re-render (more on this later). The Quick view's Adaptive Card will now display this message, since its template binds to `subTitle`.

### 3.4 - Property Pane

> Navigate to `src/adaptiveCardExtensions/helloWorld/HelloWorldAdaptiveCardExtension.ts`.

ACEs can be configured just like Web Parts. The API signatures are identical for:

- `getPropertyPaneConfiguration`
- `onPropertyPaneFieldChanged`

> Navigate to `src/adaptiveCardExtensions/helloWorld/HelloWorldPropertyPane.ts`.

The default scaffolding for ACEs uses a new API, which aims to minimize the bundle size when the
component is not in `Edit` mode. `loadPropertyPaneResources` utilizes Webpack's chunking feature
to separate the Property Pane specific code into its own JS file, which can then be loaded on demand.

In addition to returning the Property Pane configuration, the `HelloWorldPropertyPane` class be used
to encapsulate all your `Edit` mode logic.

### 3.4.1 - Properties

Other than the `Card size` field, the scaffolded ACE has three configurable fields, which are defined in `getPropertyPaneConfiguration`:

1. `title`
2. `iconProperty`
3. `description`

> **NOTE**: Card views are designed to automatically work across all card sizes. Aside from specifying
a default card size, ACEs cannot control this property.

The `title` and `iconProperty` properties are used in the ACE's `title` and `iconProperty` getters, respectively, to configure the card's title and icon: 

```typescript
public get title(): string {
  return this.properties.title;
}
```
> **Note**: The `title` value is used in the title of the Property Pane and the title displayed on the Card. 

```typescript
protected get iconProperty(): string {
  return this.properties.iconProperty || require('./assets/sharepointlogo.png');
}
```
> **Note**: The `iconProperty` value is the URL of the icon used by Card views, by default. 


### 3.5 - Re-rendering

Re-rendering happens when a property is updated in the PropertyPane or if `setState` is called.

> Update the Property Pane "Description Field" value. This will update the description of the Card.

> Navigate to `src/adaptiveCardExtensions/helloWorld/HelloWorldAdaptiveCardExtension.ts`.

As a trivial example, update the `subTitle` value when the `description` is updated during `onPropertyPaneFieldChanged`

```typescript
protected onPropertyPaneFieldChanged(propertyPath: string, oldValue: any, newValue: any): void {
  if (propertyPath === 'description') {
    this.setState({
      subTitle: newValue
    });
  }
}
```

Passing `setState` a `Partial<TState>` object will update all Views with the new values. Updating the "Description Field" in the Property Pane will now update the `subTitle` displayed on the Quick view.

> **Note**: If no value or identical values are passed, a re-render will still occur.

`setState` is not just limited to the Property Pane. It can be used in response to receiving new data
or as a result of some user action.

### 3.5.1 - State
`state` must be initialized before calling `setState`, and it can only be initialized once.

```typescript
public onInit(): Promise<void> {
  this.state = {
    subTitle: 'No button clicked'
  };
  // ...
}
```

Unlike with `properties`, `state` is not persisted past the current session and should only be used for
ephemeral View state.

> **Note:** The scaffolded AdaptiveCardExtension maintains a  `description` property in the `state` object. This is obsolete, since the AdaptiveCardExtension and all its views can simply reference the `description` stored in `properties`. 

## 4 - Card designer

The Card designer is a first-party ACE, which can be used to prototype different static
layouts or behaviors for your ACE. Add the "Card designer" from the toolbox and use the Property Pane to change its
look and feel.

![](https://github.com/microsoft/Viva-Connections-Extensibility-Private-Beta/blob/master/assets/lab1-static-ace.png?raw=true)

You can use the Adaptive Card templating engine to build complex UX scenarios. Get inspired with
samples at https://adaptivecards.io/samples/.

## Conclusion

After this lab you should be familiar with:
- Scaffolding an Adaptive Card Extension
- Registering Views
- Changing the Card view and Quick view
- Basic action handling
- Changing the Property Pane
- Defer loading the Property Pane
- How to use `state`
- Difference between `properties` and `state`
- Card designer