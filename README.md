# paquete de animaciones free
para tu proyecto
// Detectar si el jugador presiona la tecla de agacharse (C o Ctrl)
bool estaAgachado = Input.GetKey(KeyCode.LeftControl);
animator.SetBool("isCrouching", estaAgachado);

if (estaAgachado) {
    characterController.height = 1.2f; // Reduce la altura
} else {
    characterController.height = 2.0f; // Altura normal
}
float mouseX = Input.GetAxis("Mouse X") * sensibilidad;
float mouseY = Input.GetAxis("Mouse Y") * sensibilidad;

// Rotación vertical (Cámara)
rotacionX -= mouseY;
rotacionX = Mathf.Clamp(rotacionX, -90f, 90f); // Evita que la cámara dé la vuelta completa

transform.localRotation = Quaternion.Euler(rotacionX, 0f, 0f);
// Rotación horizontal (Cuerpo del jugador)
playerBody.Rotate(Vector3.up * mouseX);
if (Input.GetKeyDown(KeyCode.E)) { // Tecla para interactuar
    RaycastHit hit;
    if (Physics.Raycast(camera.transform.position, camera.transform.forward, out hit, 3f)) {
        if (hit.collider.CompareTag("ObjetoAgarrable")) {
            // Lógica para emparentar el objeto a la mano del jugador
            hit.transform.SetParent(manoDerecha);
            hit.transform.localPosition = Vector3.zero;
        }
    }
}
