using System.Collections.Generic;
using UnityEngine;


public class TeleportingEnemy : EnemyBase
{
    [Header("360° scan")]
    public float scanInterval = 1f;             
    public float scanRadius = 1f;                
    public float scanRingShowTime = 0.15f;        

    [Header("Tracking after detection")]
    public float trackingRange = 6f;              

    [Header("Teleport")]
    public float teleportCooldown = 6f;
    public float maxTeleportDistance = 8f;
    public float teleportTriggerDistance = 3.5f;  
    public float teleportArrivalDistance = 1.5f;  
    public float teleportWindup = 0.4f;           
    public float bodyRadius = 0.4f;              
    public float minDistanceFromPlayer = 0.9f;

    float scanTimer, teleportTimer, ringTimer;
    bool scanDetected;
    LineRenderer ring;
    EnemyState returnState = EnemyState.Chase;

    protected override string TypeName => "Teleporter";

    protected override void Awake()
    {
        base.Awake();
        detectionRange = scanRadius;
        scanTimer = scanInterval;
        BuildRing();
    }

    protected override void PerceptionTick()
    {
        float dt = Time.deltaTime;
        if (teleportTimer > 0f) teleportTimer -= dt;

        scanDetected = false;                     
        scanTimer -= dt;
        if (scanTimer <= 0f)
        {
            scanTimer = scanInterval;
            ringTimer = scanRingShowTime;
            scanDetected = DistToPlayer <= scanRadius && HasLineOfSight();   
        }

        if (ringTimer > 0f) ringTimer -= dt;
        if (ring != null) ring.enabled = ringTimer > 0f;
    }

    protected override bool DetectPlayer() { return scanDetected; }

    protected override bool TrackPlayer()
    {
        return DistToPlayer <= trackingRange && HasLineOfSight();
    }


    protected override bool ShouldTeleport()
    {
        if (teleportTimer > 0f) return false;
        if (state == EnemyState.Chase) return DistToPlayer > teleportTriggerDistance;
        if (state == EnemyState.Search) return Vector2.Distance(rb.position, lastKnownPos) > teleportTriggerDistance;
        return false;
    }

    protected override void OnEnterState(EnemyState s)
    {
        base.OnEnterState(s);
        if (s == EnemyState.Teleport)
        {
            returnState = previousState == EnemyState.Search ? EnemyState.Search : EnemyState.Chase;
            Stop();
        }
    }

    protected override void DoTeleport()
    {
        Stop();
        if (stateTime < teleportWindup) return;  

        Vector2 target = returnState == EnemyState.Search ? lastKnownPos : (Vector2)player.position;

        if (TryFindDestination(target, out Vector2 dest))
        {
            Debug.DrawLine(rb.position, dest, Color.magenta, 1f);
            rb.position = dest;
            transform.position = dest;
            ResetVelocity();
            teleportTimer = teleportCooldown;
            Flash(Color.cyan, 0.25f);        
        }
        else
        {
            teleportTimer = 1f;                 
        }

        ChangeState(returnState);               
    }

    bool TryFindDestination(Vector2 target, out Vector2 dest)
    {
        Vector2 origin = rb.position;
        dest = origin;
        var candidates = new List<Vector2>();


        for (int i = 0; i < 16; i++)
        {
            float a = i * Mathf.PI * 2f / 16f;
            candidates.Add(target + new Vector2(Mathf.Cos(a), Mathf.Sin(a)) * teleportArrivalDistance);
        }

        Vector2 toTarget = target - origin;
        float reach = Mathf.Min(toTarget.magnitude, maxTeleportDistance);
        for (float f = 1f; f >= 0.2f; f -= 0.1f)
            candidates.Add(origin + toTarget.normalized * reach * f);

        float best = float.MaxValue;
        bool found = false;
        foreach (Vector2 c in candidates)
        {
            if (Vector2.Distance(origin, c) > maxTeleportDistance) continue;                  // max distance
            if (Physics2D.OverlapCircle(c, bodyRadius, obstacleMask) != null) continue;       // not inside obstacle
            if (Vector2.Distance(c, player.position) < minDistanceFromPlayer) continue;       // not on the player

            float score = Vector2.Distance(c, target);                                       // closest to target wins
            if (score < best) { best = score; dest = c; found = true; }
        }
        return found;
    }


    void BuildRing()
    {
        var go = new GameObject("ScanRing");
        go.transform.SetParent(transform, false);
        ring = go.AddComponent<LineRenderer>();
        ring.useWorldSpace = false;
        ring.loop = true;
        ring.positionCount = 40;
        ring.widthMultiplier = 0.04f;
        ring.material = new Material(Shader.Find("Sprites/Default"));
        ring.startColor = ring.endColor = Color.cyan;
        ring.sortingOrder = 5;
        float r = scanRadius / Mathf.Max(0.01f, transform.lossyScale.x);
        for (int i = 0; i < 40; i++)
        {
            float a = i * Mathf.PI * 2f / 40f;
            ring.SetPosition(i, new Vector3(Mathf.Cos(a) * r, Mathf.Sin(a) * r, 0f));
        }
        ring.enabled = false;
    }

    protected override void OnDrawGizmosSelected()
    {
        base.OnDrawGizmosSelected();
        Gizmos.color = Color.cyan; Gizmos.DrawWireSphere(transform.position, scanRadius);
        Gizmos.color = Color.gray; Gizmos.DrawWireSphere(transform.position, trackingRange);
        Gizmos.color = Color.magenta; Gizmos.DrawWireSphere(transform.position, maxTeleportDistance);
    }
}