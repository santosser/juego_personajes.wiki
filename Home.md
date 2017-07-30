JUEGO DE ASTEROIDES EN JAVA 2D
Bueno empezamos a desarrollar un juego súper sencillo en java lo ponemos el nombre como juego de asteroides.
Explicando un poco en que consiste este juego es un juego súper sencillo muy básico y fácil de jugar que tiene niveles que lo hacen un poco más complicado el juego, dispara misiles a los asteroides que vienen hacia la nave se mueve con las teclas direccionales arriba, abajo, izquierda y derecha el detalle es pasar todos los niveles sin chocar con los asteroides en el espacio.
Una imagen previa de cómo se mueve el sprite aquí solo aún puede hacer los movimientos básicos con los teclados que serían los movimientos direccionales arriba, abajo, izquierda y derecha.
 

Vamos a tener 3 clases y el sprite del avión, creamos  un paquete llamado aviones aquí imagen
   De la arquitectura:

 

CLASE AVION:
Las primeras clases la llamaremos avión en esta clase colocaremos el siguiente código estamos implementando con los siguientes códigos que vamos a mostrar a continuación:
Una explicación breve de lo que hace el código en resumen el código que se muestra a continuación realiza los movimientos básicos del avión lanza misiles aun no dispara pero con estos códigos ya podemos movernos con las teclas direccionales.


import java.awt.Image;
import java.awt.event.KeyEvent;
import javax.swing.ImageIcon;

public class avion {

    private int dx;
    private int dy;
    private int x;
    private int y;
    private Image image;

    public avion() {
        
        initCraft();
    }
    
    private void initCraft() {
      Image ii = new ImageIcon(getClass().getResource("avion.png")).getImage();
    //    ImageIcon ii = new ImageIcon("craft.png");
        image = ii;
        x = 40;
        y = 60;        
    }


    public void move() {
        x += dx;
        y += dy;
    }

    public int getX() {
        return x;
    }

    public int getY() {
        return y;
    }

    public Image getImage() {
        return image;
    }

    public void keyPressed(KeyEvent e) {
      
        int key = e.getKeyCode();
          System.out.println(""+key);

        if (key == KeyEvent.VK_LEFT) {
            dx = -1;
        }

        if (key == KeyEvent.VK_RIGHT) {
            dx = 1;
        }

        if (key == KeyEvent.VK_UP) {
            dy = -1;
        }

        if (key == KeyEvent.VK_DOWN) {
            dy = 1;
        }
    }

    public void keyReleased(KeyEvent e) {
        System.out.println("");
        int key = e.getKeyCode();

        if (key == KeyEvent.VK_LEFT) {
            dx = 0;
        }

        if (key == KeyEvent.VK_RIGHT) {
            dx = 0;
        }

        if (key == KeyEvent.VK_UP) {
            dy = 0;
        }

        if (key == KeyEvent.VK_DOWN) {
            dy = 0;
        }
    }
}

CLASE MUEVEIMAGEN:
 creamos una nueva clase y la llamaremos mueveimagen pondremos el siguiente código: lo que vamos a implementar básicamente en esta clase son los movimientos del avión lanza misiles pero solo podemos movernos en las direcciones que queramos por ahora solo esa básica función realiza ahora 

import java.awt.EventQueue;
import javax.swing.JFrame;

public class mueveimagen extends JFrame {

    public mueveimagen() {
        super("http://javayotros.blogspot.com/");
        initUI();
    }
    
    private void initUI() {
        
        add(new tablero());
        
        setSize(400, 300);
        setResizable(false);
        
        setTitle("http://javayotros.blogspot.com/");
        setLocationRelativeTo(null);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    }

    public static void main(String[] args) {
        
        EventQueue.invokeLater(new Runnable() {
            @Override
            public void run() {
                
                mueveimagen ex = new mueveimagen();
                ex.setVisible(true);
            }
        });
    }
}




CLASE TABLERO:
Agregaremos otra clase llamada tablero que se va a encargar de dibujar todo 

import java.awt.Color;
import java.awt.Graphics;
import java.awt.Graphics2D;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
import javax.swing.JPanel;
import javax.swing.Timer;


public class tablero extends JPanel implements ActionListener {

    private Timer timer;
    private avion craft;
    private final int DELAY = 10;

    public tablero() {

        initBoard();
    }
    
    private void initBoard() {
        
        addKeyListener(new TAdapter());
        setFocusable(true);
        setBackground(Color.BLACK);

        craft = new avion();

        timer = new Timer(DELAY, this);
        timer.start();        
    }


    @Override
    public void paintComponent(Graphics g) {
        super.paintComponent(g);

        doDrawing(g);

        Toolkit.getDefaultToolkit().sync();
    }

    private void doDrawing(Graphics g) {
        
        Graphics2D g2d = (Graphics2D) g;
        g2d.drawImage(craft.getImage(), craft.getX(), craft.getY(), this);        
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        
        craft.move();
        repaint();  
    }

    private class TAdapter extends KeyAdapter {

        @Override
        public void keyReleased(KeyEvent e) {
            craft.keyReleased(e);
        }

        @Override
        public void keyPressed(KeyEvent e) {
            craft.keyPressed(e);
        }
    }
}

Finalmente el sprite de la imagen del avión

lo colocamos al lado para que funcione
 
El mueve hacia los lados obviamente faltan los misiles y los asteroides o extraterrestres eso lo realizaremos según se vaya avanzando el proyecto más adelante.


PARTE DEL DISPARO DE LOS MISILES
Bueno en la entrada anterior estaba realizando el juego de aviones contra extraterrestres, el cual solo movía el avión un sprite de avión pero ahora este juego no solo mueve el avión si no que dispara misiles y colisiona, también los aliens atacando, bueno lo primero que vamos a hacer es crear una clase llamada Alien la vamos a extender como un sprite aquí el código:
Un pequeño imagen de lo debe realizar el codigo
 
A continuación el código:
CLASE ALIEN:
public class Alien extends Sprite {

    private final int INITIAL_X = 400;

    public Alien(int x, int y) {
        super(x, y);

        initAlien();
    }

    private void initAlien() {

        loadImage("alien.png");
        getImageDimensions();
    }

    public void move() {

        if (x < 0) {
            x = INITIAL_X;
        }

        x -= 1;
    }
}

CLASE SPRITE
Luego creamos otra clase llamada Sprite la que se va encargar del movimiento de las imágenes que estamos implementando en el juego lo que vamos a hacer es dar animación a todas las imágenes que estamos utilizando en este juego que vendrían a ser los sprite por ejemplo lo que se podría hacer con una persona corriendo poniendo varios imágenes podemos simular como si estuvieran corriendo realmente.
import java.awt.Image;
import java.awt.Rectangle;
import javax.swing.ImageIcon;

public class Sprite {

    protected int x;
    protected int y;
    protected int width;
    protected int height;
    protected boolean vis;
    protected Image image;

    public Sprite(int x, int y) {

        this.x = x;
        this.y = y;
        vis = true;
    }

    protected void getImageDimensions() {

        width = image.getWidth(null);
        height = image.getHeight(null);
    }

    protected void loadImage(String imageName) {
  Image ii = new ImageIcon(getClass().getResource(imageName)).getImage();
      //  ImageIcon ii = new ImageIcon(imageName);
        image = ii;
    }

    public Image getImage() {
        return image;
    }

    public int getX() {
        return x;
    }

    public int getY() {
        return y;
    }

    public boolean isVisible() {
        return vis;
    }

    public void setVisible(Boolean visible) {
        vis = visible;
    }

    public Rectangle getBounds() {
        return new Rectangle(x, y, width, height);
    }
}
Seguimos con la clase llamada avión el cual pondremos el siguiente código cargamos en imagen de forma dinámico en la posición xy y tenemos el relist la cantidad de misiles cuando se mueven y tomar los misiles:




import java.awt.event.KeyEvent;
import java.util.ArrayList;

public class avion extends Sprite {

    private int dx;
    private int dy;
    private ArrayList missiles;

    public avion(int x, int y) {
        super(x, y);

        initCraft();
    }

    private void initCraft() {
        
        missiles = new ArrayList();
        loadImage("avion.png");
        getImageDimensions();
    }

    public void move() {

        x += dx;
        y += dy;

        if (x < 1) {
            x = 1;
        }

        if (y < 1) {
            y = 1;
        }
    }

    public ArrayList getMissiles() {
        return missiles;
    }

    public void keyPressed(KeyEvent e) {

        int key = e.getKeyCode();

        if (key == KeyEvent.VK_SPACE) {
            fire();
        }

        if (key == KeyEvent.VK_LEFT) {
            dx = -1;
        }

        if (key == KeyEvent.VK_RIGHT) {
            dx = 1;
        }

        if (key == KeyEvent.VK_UP) {
            dy = -1;
        }

        if (key == KeyEvent.VK_DOWN) {
            dy = 1;
        }
    }

    public void fire() {
        missiles.add(new misil(x + width, y + height / 2));
    }

    public void keyReleased(KeyEvent e) {

        int key = e.getKeyCode();

        if (key == KeyEvent.VK_LEFT) {
            dx = 0;
        }

        if (key == KeyEvent.VK_RIGHT) {
            dx = 0;
        }

        if (key == KeyEvent.VK_UP) {
            dy = 0;
        }

        if (key == KeyEvent.VK_DOWN) {
            dy = 0;
        }
    }
}

CLASE COLISION:
Seguimos con la clase colisión que va ser un Jframe pondremos el siguiente código le damos en iniciar el tablero:




import java.awt.EventQueue;
import javax.swing.JFrame;

public class colision extends JFrame {

    public colision() {
        
        initUI();
    }
    
    private void initUI() {
        
        add(new tablero());
        
        setResizable(false);
        pack();
        
        setTitle("Collision");
        setLocationRelativeTo(null);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    }

    public static void main(String[] args) {
        
        EventQueue.invokeLater(new Runnable() {
            @Override
            public void run() {
                colision ex = new colision();
                ex.setVisible(true);
            }
        });
    }
}

CLASE MISIL:

Seguimos con la clase misil obviamente se va a encargar de los disparos hacia los asteroides enviamos el array list también va ser de tipo sprite y las cantidades de misiles si van a ser mucho mas o menes dependiendo del nivel del juego: 


public class misil extends Sprite {

    private final int BOARD_WIDTH = 390;
    private final int MISSILE_SPEED = 2;

    public misil(int x, int y) {
        super(x, y);

        initMissile();
    }
    
    private void initMissile() {
        
        loadImage("misil.png");
        getImageDimensions();        
    }

    public void move() {
        
        x += MISSILE_SPEED;
        
        if (x > BOARD_WIDTH)
            vis = false;
    }
}


CLASE TABLERO: de tipo frame donde van a tener todas las gráficas añadimos los movimientos de cada objeto y el mensaje de game over cuando pierden y cuando hace una colisión y cuando explota
Por último la clase tablero donde se va a encargar de dibujar todo: 



import java.awt.Color;
import java.awt.Dimension;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.Graphics;
import java.awt.Rectangle;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
import java.util.ArrayList;
import javax.swing.JPanel;
import javax.swing.Timer;

public class tablero extends JPanel implements ActionListener {

    private Timer timer;
    private avion craft;
    private ArrayList aliens;
    private boolean ingame;
    private final int ICRAFT_X = 40;
    private final int ICRAFT_Y = 60;
    private final int B_WIDTH = 400;
    private final int B_HEIGHT = 300;
    private final int DELAY = 15;

    private final int[][] pos = {
        {2380, 29}, {2500, 59}, {1380, 89},
        {780, 109}, {580, 139}, {680, 239},
        {790, 259}, {760, 50}, {790, 150},
        {980, 209}, {560, 45}, {510, 70},
        {930, 159}, {590, 80}, {530, 60},
        {940, 59}, {990, 30}, {920, 200},
        {900, 259}, {660, 50}, {540, 90},
        {810, 220}, {860, 20}, {740, 180},
        {820, 128}, {490, 170}, {700, 30}
    };

    public tablero() {

        initBoard();
    }

    private void initBoard() {

        addKeyListener(new TAdapter());
        setFocusable(true);
        setBackground(Color.BLACK);
        ingame = true;

        setPreferredSize(new Dimension(B_WIDTH, B_HEIGHT));

        craft = new avion(ICRAFT_X, ICRAFT_Y);

        initAliens();

        timer = new Timer(DELAY, this);
        timer.start();
    }

    public void initAliens() {
        aliens = new ArrayList();

        for (int[] p : pos) {
            aliens.add(new Alien(p[0], p[1]));
        }
    }

    @Override
    public void paintComponent(Graphics g) {
        super.paintComponent(g);

        if (ingame) {

            drawObjects(g);

        } else {

            drawGameOver(g);
        }

        Toolkit.getDefaultToolkit().sync();
    }

    private void drawObjects(Graphics g) {

        if (craft.isVisible()) {
            g.drawImage(craft.getImage(), craft.getX(), craft.getY(),
                    this);
        }

        ArrayList ms = craft.getMissiles();

        for (misil m : ms) {
            if (m.isVisible()) {
                g.drawImage(m.getImage(), m.getX(), m.getY(), this);
            }
        }

        for (Alien a : aliens) {
            if (a.isVisible()) {
                g.drawImage(a.getImage(), a.getX(), a.getY(), this);
            }
        }

        g.setColor(Color.WHITE);
        g.drawString("Aliens left: " + aliens.size(), 5, 15);
    }

    private void drawGameOver(Graphics g) {

        String msg = "Game Over";
        Font small = new Font("Helvetica", Font.BOLD, 14);
        FontMetrics fm = getFontMetrics(small);

        g.setColor(Color.white);
        g.setFont(small);
        g.drawString(msg, (B_WIDTH - fm.stringWidth(msg)) / 2,
                B_HEIGHT / 2);
    }

    @Override
    public void actionPerformed(ActionEvent e) {

        inGame();

        updateCraft();
        updateMissiles();
        updateAliens();

        checkCollisions();

        repaint();
    }

    private void inGame() {
        
        if (!ingame) {
            timer.stop();
        }
    }

    private void updateCraft() {

        if (craft.isVisible()) {
            craft.move();
        }
    }

    private void updateMissiles() {

        ArrayList ms = craft.getMissiles();

        for (int i = 0; i < ms.size(); i++) {

            misil m = ms.get(i);

            if (m.isVisible()) {
                m.move();
            } else {
                ms.remove(i);
            }
        }
    }

    private void updateAliens() {

        if (aliens.isEmpty()) {

            ingame = false;
            return;
        }

        for (int i = 0; i < aliens.size(); i++) {

            Alien a = aliens.get(i);
            if (a.isVisible()) {
                a.move();
            } else {
                aliens.remove(i);
            }
        }
    }

    public void checkCollisions() {

        Rectangle r3 = craft.getBounds();

        for (Alien alien : aliens) {
            Rectangle r2 = alien.getBounds();

            if (r3.intersects(r2)) {
                craft.setVisible(false);
                alien.setVisible(false);
                ingame = false;
            }
        }

        ArrayList ms = craft.getMissiles();

        for (misil m : ms) {

            Rectangle r1 = m.getBounds();

            for (Alien alien : aliens) {

                Rectangle r2 = alien.getBounds();

                if (r1.intersects(r2)) {
                    m.setVisible(false);
                    alien.setVisible(false);
                }
            }
        }
    }

    private class TAdapter extends KeyAdapter {

        @Override
        public void keyReleased(KeyEvent e) {
            craft.keyReleased(e);
        }

        @Override
        public void keyPressed(KeyEvent e) {
            craft.keyPressed(e);
        }
    }
}

Ya teniendo las clases vamos a cargar los sprites el recorte uno por uno aquí las imagens: 


 

 

 
Y finalmente por fin: la  arquitectura de las clases:

 
MANUAL DE USUARIO
Este juego es súper sencillo y muy básico para grandes y chicos para pasar un momento divertido sin aburrimiento pasándole navegando por el espacio matando aliens y colisionando con los asteroides subir de nivel, 
Mientras vas subiendo el nivel más complicado se hace el juego la velocidad de los asteroides son más rápidos tienes que derribar lo más pronto posible caso contrario cuando hay colisión con un asteroide pierdes el juego y empiezas del primer nivel.
Imagen breve del juego:
 
 Moverse con las teclas de navegación de su pc arriba, abajo, izquierda y derecha y disparar el misil con la barra espaciador del teclado para derribar el asteroide y jamás pero jamás colisionar con los asteroides porque pierdes el juego y cada vez que vas ganando el juego el nivel de dificultad va en aumento.

