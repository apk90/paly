# paly
using UnityEngine;  public class Player : MonoBehaviour {     public float speed = 5f;      void Update()     {         float move = Input.GetAxis("Horizontal");         transform.Translate(new Vector3(move * speed * Time.deltaTime, 0, 0));     } }
