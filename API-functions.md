#### How can it be used?     
By applying the functions given by the API. These functions can be triggered on certain events:

```javascript
UxBeginUseCase( [Target use case], [Trigger element] )
```
```javascript
UxCompleteUseCase( [Target use case], [Trigger element]  )
```
```javascript
UxBeginAction( [Target use case], [Target action], [Trigger element] )
```
```javascript
UxCompleteAction( [Target use case], [Target action], [Trigger element] )
```
```javascript
UxBeginStep( [Target use case], [Target action], [Target step], [Trigger element] )
```
```javascript
UxCompleteStep( [Target use case], [Target action], [Target step], [Trigger element] )
```
```javascript
UxSetInteraction( [Trigger element] )
```
```javascript
UxCompleteSession()
```

```Target use case```, ```Target action``` and ```Target step``` are the ID's from the UseCaseData.json file.