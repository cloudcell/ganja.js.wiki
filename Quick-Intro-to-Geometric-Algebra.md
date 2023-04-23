# A Very Basic Introduction

Geometric algebra (GA), also known as Clifford algebra, is actually a set of algebras that can be aggregated into several groups. Whenever you read any material, make sure you are aware of what particular "variety" Clifford algebra the text describes. The variety is defined by the signature that is expressed by _Cl_ p,q,r where p, q, and r determine the mathematical properties of the algebra, i.e. the behavior of the basic units (called 'multivectors') and operations over them.

Here is an excellent [introduction into geometric/Clifford algebra](https://www.researchgate.net/publication/228955605_A_brief_introduction_to_Clifford_algebra) which deals with its two varieties: homogeneous and conformal algebras. The primary focus of this wiki will be on the homogeneous algebra, or projective geometric algebra (PGA).

## Arithmetic Units of GA
* **Multivector** -- the key operand.
* **Grade** -- the number of the basis vectors associated with the component of a multivector determine the grade. The scalar portion of a multivector has a grade of zero.

## Arithmetic Operations of GA
* **Geometric product** (GP) -- the key operation. The rules of the multiplication are exhaustively described by the Cayley table. There is only one identity that breaks the GP up into two symmetric product and antisymmetric (aka **commutator**) product as follows:

![image](https://user-images.githubusercontent.com/4019314/233867209-ee646cfa-5b60-43b9-bce9-3e42dc7b8217.png)

All other products cover portions of the Cayley table; however, there is no other decomposition of the geometric product that works in all situations (i.e. there is no identity that will be true for arbitrary multivectors that would describe the decomposition of the geometric product into its components consisting of other types of products in a mutually exclusive and collectively exhaustive fashion). Some internet materials might create a false impression that there is a universal decomposition of the geometric product of two arbitrary multivectors; however, it is not the case. Other identities that decompose the GP work only in specific cases, say, for a bivector and a multivector or between two multivectors of grade 1.

A Cayley table for Cl(2,0,1)

![image](https://user-images.githubusercontent.com/4019314/233866877-9bc5b887-2a8e-4f5c-8d10-7052d1d1cddb.png)

* **Outer product** (aka wedge product, exterior product) -- the product in which the resulting grade is equal to the **sum** of the grades of the components being multiplied, as specified by the following formula:

![image](https://user-images.githubusercontent.com/4019314/233866198-5145e6eb-a512-4947-8428-e317d23e2d38.png)

* **Inner product** (aka dot product) -- the product in which the resulting grade is equal to the **absolute difference** of the grades of the components being multiplied, as specified by the following formula:

![image](https://user-images.githubusercontent.com/4019314/233866336-07e0f17a-c0b7-4fcd-a789-9aedc63ca491.png)

* **Left contraction** -- the product in which the resulting grade is equal to the **non-negative difference** of the grades of the components being multiplied as follows:

![image](https://user-images.githubusercontent.com/4019314/233866304-8efa9e41-ea3c-4c5c-9583-2862660a534d.png)

* **Right contraction** -- the product in which the resulting grade is equal to the **non-negative difference** of the grades of the components being multiplied as follows:

![image](https://user-images.githubusercontent.com/4019314/233866312-433c3055-7da0-4fb9-9c23-a8fc59d19345.png)

* **Scalar product** -- the product in which the resulting grade of the grades of the components being multiplied is equal to **zero** as follows:

![image](https://user-images.githubusercontent.com/4019314/233866274-0b8b3346-574f-40d7-85fd-640457026c41.png)

* **Commutator product** -- there exists no more convenient formulation other than the following:

![image](https://user-images.githubusercontent.com/4019314/233865852-04f8a1fa-85da-4e13-9ace-a5a645573ba0.png)

## Useful identities

![image](https://user-images.githubusercontent.com/4019314/233866382-8a817b98-a1c7-4c0b-99d5-dfe1b61be537.png)

## Visuals of key concepts

**Key Products**

Blue dots represent the wedge/outer/exterior product, while red dots represent the inner/dot product

### 2D PGA
![image](https://user-images.githubusercontent.com/4019314/233868904-4a90100d-f9e8-457c-8475-296f6efdcf47.png)

### 3D PGA
![image](https://user-images.githubusercontent.com/4019314/233869151-4d1210f0-4f52-433a-b395-7f7cd1beec0e.png)



# References:

[1] https://www.researchgate.net/publication/2842332_The_Inner_Products_of_Geometric_Algebra

[2] https://www.sciencedirect.com/book/9780123694652/geometric-algebra-for-computer-science

[3] https://en.wikipedia.org/wiki/Geometric_algebra

[4] Thanks to @aap from the bivector.net Discord channel for marking the visuals for the outer and inner products

[5] https://bivector.net/tools.html?p=2&q=0&r=1




