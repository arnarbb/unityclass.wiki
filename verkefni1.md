video af leiknum í spilun!! (ekkert hljóð):
https://youtu.be/002WHWy4GU8



# kóðin:

## PlayerController:

'''javascript
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    // einka breytur
    private float speed = 5.0f;
    private float turnSpeed = 25.0f;
    private float horizontalInput;
    private float forwardInput;

    // Start er kallað fyrir fyrstu rammauppfærsluna
    void Start()
    {
        
    }

    // Uppfærsla er kölluð einu sinni á ramma
    void Update()
    {
        horizontalInput = Input.GetAxis("Horizontal");
        forwardInput = Input.GetAxis("Vertical");

        transform.Translate(Vector3.forward * Time.deltaTime * speed * forwardInput);
        transform.Rotate(Vector3.up, Time.deltaTime * turnSpeed * horizontalInput);
    }
}
'''