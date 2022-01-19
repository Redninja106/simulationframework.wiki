# `ICanvas`

## Width
```cs
float Width { get; }
```
The width of the surface which this canvas is rendering to, in pixels.

## Height
```cs
float Height { get; }
```
The height of the surface which this canvas is rendering to, in pixels.

## Flush
```cs
void Flush();
```
Waits for all queued drawing to finish.

## GetSurface
```cs
ISurface GetSurface();
```
Gets the surface which the canvas renders to. If the canvas is rendering to the video output (usually a window), this function returns `null`.

## Clear
```cs
void Clear(Color color);
```
Clears the entire output to the provided color.

## DrawLine
```cs
void DrawLine(float x1, float y1, float x2, float y2, Color color, Alignment alignment);
void DrawLine(Vector2 p1, Vector2 p2, Color color, Alignment alignment);
```
Draws a line between the two provided points. The properties of the line can be configured using `SetStrokeWidth(float)`.
