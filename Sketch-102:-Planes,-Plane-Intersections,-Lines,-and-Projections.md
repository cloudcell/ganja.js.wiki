To demonstrate how powerful geometric algebra is, let's add a few more points and define two functions to define a planes and lines.
The following sketch is based on the sketch 101 with functions mentioned above and their dynamic use within the graph function.
```
// Create a Clifford Algebra with 3,0,1 metric
Algebra(3,0,1,()=>{
    var point = (x,y,z)=>x*1e032+y*1e013+z*1e021+1e123; // point function

    // define a plane using the regressive product operator, a.k.a. the V product, a.k.a. the "join" operator
    // using a function so that the graph can be dynamically updated/animated later
    var plane = (a,b,c)=>a&b&c;

    // define a line using the outer product operator, a.k.a. the wedge/exterior product, a.k.a. the "meet" operator
    // using a function so that the graph can be dynamically updated/animated later
    var line = (a,b)=>a^b;

    // Define points as multivectors
    var A=point(0,.9,0);
    var B=point(.8,-1,-.9);
    var C=point(-.9,-1,-.9);
    var D=point(0,0,0);
    var E=point(-0.5,0.5,-1);
    var F=point(0.5,0.5,1.5);

    // Produce a graph in 3D
    document.body.appendChild(this.graph(()=>{
        // Define planes within the graph() function so that the graph can be
        // dynamically updated/animated as we move the points
        var p1 = plane(A,B,C);
        var p2 = plane(D,E,F);

        // meet planes in a line
        var l1 = line(p1,p2);
        return [
            0x333333,A,"A",B,"B",C,"C",D,"D",E,"E",F,"F",   // draw points
            0x33BBEE,[A,B,C],                               // draw a face
            0xCCFFCC,[D,E,F],                               // draw a face
            0x009988,[A,B],[A,C],[B,C],                     // draw edges
            0xAA0000,l1,"l1",                               // draw the line
        ];
    },{
        grid:true,      // draw a grid
        labels:true,    // draw axis labels
        lineWidth:3,    // set the width of the lines connecting the points
    })); // end of graph
}); // end of Algebra
```

With just 3 lines of code, one can define a section between two planes.

![image](https://user-images.githubusercontent.com/4019314/232801417-57a68232-8884-4b0a-9586-8f0bd3153b55.png)

If this is not impressive enough, we can add another point and draw lines perpendicular to the planes defined previously:

```
// Create a Clifford Algebra with 3,0,1 metric
Algebra(3,0,1,()=>{
    var point = (x,y,z)=>x*1e032+y*1e013+z*1e021+1e123; // point function

    // define a plane using the regressive product operator, a.k.a. the V product, a.k.a. the "join" operator
    // using a function so that the graph can be dynamically updated/animated later
    var plane = (a,b,c)=>a&b&c;

    // define a line using the outer product operator, a.k.a. the wedge/exterior product, a.k.a. the "meet" operator
    // using a function so that the graph can be dynamically updated/animated later
    var line = (a,b)=>a^b;

    // Define points as multivectors
    var A=point(0,.9,0);
    var B=point(.8,-1,-.9);
    var C=point(-.9,-1,-.9);
    var D=point(0,0,0.5);
    var E=point(-0.5,0.5,-1);
    var F=point(0.5,0.5,1.5);
    var O=point(0,0,0);

    // Produce a graph in 3D
    document.body.appendChild(this.graph(()=>{
        // Define planes within the graph() function so that the graph can be
        // dynamically updated/animated as we move the points
        var p1 = plane(A,B,C);
        var p2 = plane(D,E,F);

        // meet planes in a line
        var l1 = line(p1,p2);
        return [
            0x333333,A,"A",B,"B",C,"C",D,"D",E,"E",F,"F",O,"O", // draw points
            0x33BBEE,[A,B,C],                                   // draw a face
            0xCCFFCC,[D,E,F],                                   // draw a face
            0x009988,[A,B],[A,C],[B,C],                         // draw edges
            0xAA0000,l1,"l1",                                   // draw the line
            0x0000FF,[O,(p1<<O)*p1],"prj1",                     // draw a line perpendicular to the plane p1
            0x00FF00,[O,(p2<<O)*p2],"prj2",                     // draw a line perpendicular to the plane p2
        ];
    },{
        grid:true,      // draw a grid
        labels:true,    // draw axis labels
        lineWidth:3,    // set the width of the lines connecting the points
    })); // end of graph
}); // end of Algebra
```

If you move the points a bit, you can see how the projection of the point 'O' on the planes gets dynamically updated with just 2 lines of code:

![image](https://user-images.githubusercontent.com/4019314/232818271-d2504406-a417-4079-95d3-bbf2b133da8c.png)

[Here](https://github.com/cloudcell/ganja.js/wiki/Unofficial-GANJA-Manual) you can find a quick reference to the programming conventions used to express mathematical operations with multivectors.

Below are screenshots from Course Notes on Geometric Algebra for Computer Graphics (SIGGRAPH 2019) by Charles G. Gunn, Ph.D. The course notes can be downloaded from arxiv.org [using this link](https://arxiv.org/pdf/2002.04509.pdf). The tables below demonstrate basic operations that can be easily performed on the level of multivectors.

**Table 1: A sample of geometric constructions and formulas in 3D using PGA (assuming normalized arguments)**

![image](https://user-images.githubusercontent.com/4019314/232820506-fedaa0e9-7abf-4205-b131-2f96b873a1cb.png)

**Table 2: More formulas in 3D using PGA focused on motors and bivectors**

![image](https://user-images.githubusercontent.com/4019314/232821029-f3992b03-dccc-43e1-ada8-eae4404ac0ac.png)


