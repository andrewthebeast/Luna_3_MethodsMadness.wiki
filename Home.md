package luna_3_methodsmadness1;

import javafx.application.Application; 
import javafx.scene.Group; 
import javafx.scene.Scene; 
import javafx.scene.canvas.Canvas; 
import javafx.scene.canvas.GraphicsContext; 
import javafx.scene.paint.Color; 
import javafx.scene.shape.ArcType; 
import javafx.stage.Stage;

public class luna_3_methodsmadness1 extends Application {

public static void main(String[] args) {
    launch(args);
}

@Override
public void start(Stage primaryStage) {
    primaryStage.setTitle("Drawing Operations Test");
    Group root = new Group();
    Canvas canvas = new Canvas(300, 380);
    GraphicsContext gc = canvas.getGraphicsContext2D();
    //drawShapes2(gc);
    drawHead(gc);
    drawMask(gc);
    drawMask2(gc);
    drawFace(gc);
    root.getChildren().add(canvas);
    primaryStage.setScene(new Scene(root));
    primaryStage.show();
}

private void drawHead(GraphicsContext gc) {
    gc.setFill(Color.rgb(105, 105, 105));
    gc.setStroke(Color.BLACK);
    gc.fillOval(60, 60, 150, 150);
    gc.strokeOval(60, 60, 150, 150);

}
private void drawMask(GraphicsContext gc) {
    gc.setStroke(Color.BLACK);
    gc.strokeArc(63, 95, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 130, 144, 50, 0, -180, ArcType.OPEN);
}

private void drawMask2(GraphicsContext gc) {
    gc.setStroke(Color.rgb(255, 255, 240));
    gc.strokeArc(63, 96, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 97, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 98, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 99, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 100, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 101, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 102, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 103, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 104, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 105, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 106, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 107, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 108, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 109, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 109, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 110, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 111, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 112, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 113, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 114, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 115, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 116, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 117, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 118, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 119, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 120, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 120, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 121, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 122, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 123, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 124, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 125, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 125, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 126, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 127, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 128, 145, 50, 0, -180, ArcType.OPEN);
    gc.strokeArc(63, 129, 145, 50, 0, -180, ArcType.OPEN);

}

    public void drawFace(GraphicsContext gc) { 
        gc.setStroke(Color.BLACK);
        gc.strokeOval(105, 150, 10, 20);
        gc.strokeOval(d, d1, d2, d3);
        
    }
        }