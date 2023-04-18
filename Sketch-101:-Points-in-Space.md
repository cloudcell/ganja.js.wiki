Open [GANJA Coffeeshop](https://enkimute.github.io/ganja.js/examples/coffeeshop.html). Open your favorite JavaScript Editor and create an empty file. Your workspace should look roughly like this:

![image](https://user-images.githubusercontent.com/4019314/232678965-523bbfaf-7cfd-4eff-9d23-1ef0abe9a391.png)

Now, shift the frame to the left and close the banner at the top by pressing on the close button.

![image](https://user-images.githubusercontent.com/4019314/232679731-b08f51a1-c3e3-49b4-8f0c-763ac046d2d7.png)

Now you should see something like this: 

![image](https://user-images.githubusercontent.com/4019314/232679944-acdd929e-67b8-444f-8e38-1f6eec7dfb98.png)

Open your JavaScript file in the file manager and drag and drop it to the code panel of the Coffeeshop website:

![image](https://user-images.githubusercontent.com/4019314/232680880-178ecc1a-052c-41ab-99bd-1315a4be2887.png)

Now take the following code and copy-paste it into your script editor and save it.

```
// Create a Clifford Algebra with 3,0,1 metric
Algebra(3,0,1,()=>{
    var point = (x,y,z)=>x*1e032+y*1e013+z*1e021+1e123; // point function

    // Define multivectors
    var A=point(0,.9,0);
    var B=point(.8,-1,-.9);
    var C=point(-.9,-1,-.9);
    var D=point(0,0,0);

    // Produce a graph in 3D
    document.body.appendChild(this.graph(()=>{
        return [
            0x333333,A,"A",B,"B",C,"C",D,"D",    // draw points
            0x33BBEE,[A,B,C],                    // draw a face
            0x009988,[A,B],[A,C],[B,C],          // draw edges edges
        ];
    },{
        grid:true,      // draw a grid
        labels:true,    // draw axis labels
        lineWidth:3     // set the width of the lines connecting the points
    })); // end of graph
}); // end of Algebra
```

Now, your screen might look something like this:

![image](https://user-images.githubusercontent.com/4019314/232774421-5585eb3f-99fa-4645-b05b-7a6d73173ad0.png)

Ganja interface allows you to move the camera as well as the points. So you may want to adjust the view so it looks something like this.

![image](https://user-images.githubusercontent.com/4019314/232775236-0d2df180-8db1-487d-994f-e817d12c3d17.png)

This sketch shows the foundations of the platform. The next sketch will demonstrate basic operations with multivectors of geometric algebra within ganja.
