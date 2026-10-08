using UnityEngine;


public class PlayerHealth : MonoBehaviour
{
    public int maxHealth = 100;
    public float respawnDelay = 1.5f;

    int current;
    bool dead;
    float flash;
    Vector2 startPos;
    SpriteRenderer sr;
    Color baseColor;
    Rigidbody2D rb;

    void Awake()
    {
        current = maxHealth;
        sr = GetComponent<SpriteRenderer>();
        baseColor = sr.color;
        rb = GetComponent<Rigidbody2D>();
        startPos = transform.position;
    }

    public void TakeDamage(int dmg)
    {
        if (dead) return;
        current = Mathf.Max(0, current - dmg);
        flash = 0.15f;
        if (current == 0) { dead = true; Invoke(nameof(Respawn), respawnDelay); }
    }

    void Update()
    {
        if (flash > 0f) flash -= Time.deltaTime;
        sr.color = flash > 0f ? Color.red : baseColor;
        if (Input.GetKeyDown(KeyCode.R)) Respawn();
    }

    void Respawn()
    {
        CancelInvoke();
        current = maxHealth;
        dead = false;
        rb.position = startPos;
        transform.position = startPos;
    }

}