using System.Collections.Generic;
using UnityEngine;

public enum EnemyState { Idle, Patrol, Chase, Attack, Search, Teleport }

[RequireComponent(typeof(Rigidbody2D))]
[RequireComponent(typeof(SpriteRenderer))]
public abstract class EnemyBase : MonoBehaviour
{
    [Header("Movement")]
    public float patrolSpeed = 1.5f;
    public float chaseSpeed = 3f;
    public float acceleration = 15f;              
    public float snapToExactDistance = 0.8f;      

    [Header("Perception")]
    public float detectionRange = 5f;
    public LayerMask obstacleMask;                

    [Header("Attack")]
    public float attackRange = 1f;
    public float attackCooldown = 1f;
    public int attackDamage = 10;
    public float attackFlashTime = 0.15f;

    [Header("Idle & Patrol")]
    public float idleTime = 2f;
    public Transform[] waypoints;                 
    public float autoPatrolRadius = 3f;
    public float waypointWaitTime = 1f;
    public float maxLegTime = 8f;                 
    [Header("Search")]
    public float lostSightGrace = 0.4f;           
    public float searchDuration = 6f;             
    public float lookTurnSpeed = 120f;           

    [Header("Debug")]
    public bool showStateLabel = true;

    public EnemyState State => state;

    // ---------- internal data ----------
    protected EnemyState state = EnemyState.Idle;
    protected EnemyState previousState = EnemyState.Idle;
    protected float stateTime;
    protected Rigidbody2D rb;
    protected SpriteRenderer sr;
    protected Transform player;
    protected PlayerHealth playerHealth;
    protected Vector2 facing = Vector2.down;
    protected Vector2 lastKnownPos;

    Vector2 desiredVel, currentVel;
    float attackTimer, lostTimer, flashTimer, waitTimer, legTimer;
    Color flashColor;
    bool waiting, searchReached;
    int patrolIndex;
    readonly List<Vector2> patrolPoints = new List<Vector2>();


    protected abstract string TypeName { get; }

    protected abstract bool DetectPlayer();

    protected abstract bool TrackPlayer();


    protected virtual void PerceptionTick() { }
    protected virtual bool ShouldTeleport() { return false; }
    protected virtual void DoTeleport() { ChangeState(EnemyState.Chase); }
    protected virtual void OnEnterState(EnemyState s)
    {
        if (s == EnemyState.Patrol)
        {
            waiting = false; legTimer = 0f;

            float best = float.MaxValue;
            for (int i = 0; i < patrolPoints.Count; i++)
            {
                float d = Vector2.Distance(rb.position, patrolPoints[i]);
                if (d < best) { best = d; patrolIndex = i; }
            }
        }
        if (s == EnemyState.Search) searchReached = false;
    }

    protected float DistToPlayer => Vector2.Distance(transform.position, player.position);


    protected virtual void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
        rb.gravityScale = 0f;
        rb.freezeRotation = true;
        sr = GetComponent<SpriteRenderer>();
        GameObject p = GameObject.FindGameObjectWithTag("Player");
        if (p != null) { player = p.transform; playerHealth = p.GetComponent<PlayerHealth>(); }
        else Debug.LogError("No object tagged 'Player' found!");
    }

    protected virtual void Start()
    {
        BuildPatrolPoints();
        ChangeState(EnemyState.Idle);
    }

    void Update()
    {
        if (player == null) return;

        stateTime += Time.deltaTime;
        if (attackTimer > 0f) attackTimer -= Time.deltaTime;

        PerceptionTick();

        switch (state)
        {
            case EnemyState.Idle: DoIdle(); break;
            case EnemyState.Patrol: DoPatrol(); break;
            case EnemyState.Chase: DoChase(); break;
            case EnemyState.Attack: DoAttack(); break;
            case EnemyState.Search: DoSearch(); break;
            case EnemyState.Teleport: DoTeleport(); break;
        }


        if (flashTimer > 0f) { flashTimer -= Time.deltaTime; sr.color = flashColor; }
        else sr.color = StateColor(state);
    }

    void FixedUpdate()
    {
        currentVel = Vector2.MoveTowards(currentVel, desiredVel, acceleration * Time.fixedDeltaTime);
        rb.MovePosition(rb.position + currentVel * Time.fixedDeltaTime);
    }


    protected void ChangeState(EnemyState next)
    {
        previousState = state;
        state = next;
        stateTime = 0f;
        lostTimer = 0f;
        OnEnterState(next);
    }


    void DoIdle()
    {
        Stop();
        
        if (stateTime >= idleTime || DetectPlayer()) ChangeState(EnemyState.Patrol);
    }


    void DoPatrol()
    {
        if (DetectPlayer()) { ChangeState(EnemyState.Chase); return; }
        if (patrolPoints.Count == 0) { Stop(); return; }

        if (waiting)
        {
            Stop();
            waitTimer -= Time.deltaTime;
            if (waitTimer <= 0f)
            {
                waiting = false; legTimer = 0f;
                patrolIndex = (patrolIndex + 1) % patrolPoints.Count;
            }
            return;
        }

        legTimer += Time.deltaTime;
        Vector2 target = patrolPoints[patrolIndex];
        if (Vector2.Distance(rb.position, target) < 0.15f || legTimer > maxLegTime)
        {
            waiting = true; waitTimer = waypointWaitTime; Stop();
            return;
        }
        MoveToward(target, patrolSpeed);
    }

    void DoChase()
    {
        if (TrackPlayer())
        {
            lostTimer = 0f;
            lastKnownPos = player.position;


            if (DistToPlayer <= attackRange) { ChangeState(EnemyState.Attack); return; }
            if (ShouldTeleport()) { ChangeState(EnemyState.Teleport); return; }

            MoveToward(lastKnownPos, chaseSpeed);
        }
        else
        {

            lostTimer += Time.deltaTime;
            MoveToward(lastKnownPos, chaseSpeed);
            if (lostTimer >= lostSightGrace) ChangeState(EnemyState.Search);
        }
    }


    void DoAttack()
    {
        Stop();
        Vector2 to = (Vector2)player.position - rb.position;
        if (to.sqrMagnitude > 0.0001f) facing = to.normalized;

        if (DistToPlayer > attackRange * 1.15f)    
        {
            ChangeState(EnemyState.Chase);
            return;
        }
        if (attackTimer <= 0f) PerformAttack();
    }

    void PerformAttack()
    {
        attackTimer = attackCooldown;
        if (playerHealth != null) playerHealth.TakeDamage(attackDamage);
        Flash(Color.white, attackFlashTime);
        Debug.DrawLine(transform.position, player.position, Color.red, 0.25f);
    }


    void DoSearch()
    {
        if (DetectPlayer()) { ChangeState(EnemyState.Chase); return; }
        if (ShouldTeleport()) { ChangeState(EnemyState.Teleport); return; }
        if (stateTime >= searchDuration) { ChangeState(EnemyState.Patrol); return; }


        if (!searchReached)
        {
            if (Vector2.Distance(rb.position, lastKnownPos) < 0.2f || stateTime > searchDuration * 0.5f)
                searchReached = true;
            else { MoveToward(lastKnownPos, patrolSpeed * 1.5f); return; }
        }


        Stop();
        facing = Rotate(facing, lookTurnSpeed * Time.deltaTime);
    }

    protected void Stop() { desiredVel = Vector2.zero; }
    protected void ResetVelocity() { desiredVel = Vector2.zero; currentVel = Vector2.zero; }

    protected void MoveToward(Vector2 target, float speed)
    {
        Vector2 to = target - rb.position;
        float dist = to.magnitude;
        if (dist < 0.05f) { Stop(); return; }

        Vector2 dir = dist > snapToExactDistance ? Snap8(to) : to / dist;
        desiredVel = dir * speed;
        facing = dir;
    }

    static Vector2 Snap8(Vector2 v)
    {
        float step = Mathf.PI / 4f;
        float a = Mathf.Round(Mathf.Atan2(v.y, v.x) / step) * step;
        return new Vector2(Mathf.Cos(a), Mathf.Sin(a));
    }

    protected static Vector2 Rotate(Vector2 v, float deg)
    {
        float r = deg * Mathf.Deg2Rad, c = Mathf.Cos(r), s = Mathf.Sin(r);
        return new Vector2(v.x * c - v.y * s, v.x * s + v.y * c);
    }

    protected bool HasLineOfSight()
    {
        RaycastHit2D hit = Physics2D.Linecast(transform.position, player.position, obstacleMask);
        return hit.collider == null;
    }

    protected void Flash(Color c, float t) { flashColor = c; flashTimer = t; }

    void BuildPatrolPoints()
    {
        patrolPoints.Clear();
        if (waypoints != null && waypoints.Length > 0)
        {
            foreach (Transform w in waypoints) if (w != null) patrolPoints.Add(w.position);
        }
        else
        {
            Vector2 o = transform.position; float r = autoPatrolRadius;
            patrolPoints.Add(o + new Vector2(r, r));
            patrolPoints.Add(o + new Vector2(r, -r));
            patrolPoints.Add(o + new Vector2(-r, -r));
            patrolPoints.Add(o + new Vector2(-r, r));
        }
    }

    static Color StateColor(EnemyState s)
    {
        switch (s)
        {
            case EnemyState.Idle: return Color.gray;
            case EnemyState.Patrol: return Color.green;
            case EnemyState.Chase: return new Color(1f, 0.55f, 0f);
            case EnemyState.Attack: return Color.red;
            case EnemyState.Search: return Color.yellow;
            case EnemyState.Teleport: return Color.magenta;
        }
        return Color.white;
    }


    protected virtual void OnDrawGizmosSelected()
    {
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(transform.position, attackRange);
    }
}