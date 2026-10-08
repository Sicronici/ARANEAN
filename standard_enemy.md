using UnityEngine;

public class StandardEnemy : EnemyBase
{
    [Header("Standard enemy")]
    [Range(10f, 360f)] public float fieldOfView = 180f;
    [Tooltip("While chasing, the player is kept until distance > detectionRange * this value")]
    public float loseRangeMultiplier = 1.3f;

    protected override string TypeName => "Standard";


    protected override bool DetectPlayer()
    {
        Vector2 to = (Vector2)player.position - (Vector2)transform.position;
        if (to.magnitude > detectionRange) return false;
        if (Vector2.Angle(facing, to) > fieldOfView * 0.5f) return false;
        return HasLineOfSight();
    }


    protected override bool TrackPlayer()
    {
        if (DistToPlayer > detectionRange * loseRangeMultiplier) return false;
        return HasLineOfSight();
    }

    protected override void OnDrawGizmosSelected()
    {
        base.OnDrawGizmosSelected();
        Vector2 f = Application.isPlaying ? facing : Vector2.down;
        Gizmos.color = Color.yellow;
        Gizmos.DrawWireSphere(transform.position, detectionRange);
        Vector2 l = Rotate(f, fieldOfView * 0.5f) * detectionRange;
        Vector2 r = Rotate(f, -fieldOfView * 0.5f) * detectionRange;
        Gizmos.DrawLine(transform.position, (Vector2)transform.position + l);
        Gizmos.DrawLine(transform.position, (Vector2)transform.position + r);
    }
}